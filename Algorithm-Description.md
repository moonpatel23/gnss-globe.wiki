How GNSS Globe turns raw receiver output into satellite positions, orbits and displays. Equations follow IS-GPS-200 (GPS) and the Galileo OS SIS ICD.

**Contents:** [Overview](#overview) · [Inputs from Android](#inputs-from-android) · [Reference frames and time](#reference-frames-and-time) · [Placement from azimuth and elevation](#satellite-placement-from-azimuth-and-elevation) · [Navigation message decoding](#navigation-message-decoding) · [Orbit propagation](#orbit-propagation) · [Orbit tracks](#orbit-tracks) · [Orbit database and sources](#orbit-database-and-sources) · [Signals](#signals-grouping-matching-and-naming) · [Displays](#displays-filters-and-the-satellite-catalog) · [Position, speed and 2D map](#position-speed-and-the-2d-map) · [Imagery and clouds](#imagery-and-live-clouds) · [Build](#build-and-distribution) · [Verification and limitations](#verification-and-known-limitations) · [Sources](#sources)

## Overview

GNSS Globe turns the tablet's own GNSS receiver output into a live 3D picture: your position, a line to every satellite in view, orbit tracks, a sky plot, signal bars and a satellite table. Everything core runs offline.

```mermaid
flowchart LR
  A["Android GNSS APIs<br/>status · fixes · nav messages · raw measurements"] -- callbacks --> B["MainActivity.kt<br/>decoders · orbit database · CelesTrak"]
  B -- "JSON ~1 Hz" --> C["Web page (WebView)<br/>gnss.js · satdb.js · index.html"]
  C --> D["3D globe<br/>Cesium 3D"]
  C --> E["2D local map<br/>Cesium 2D"]
  C --> F["Sky plot, signals<br/>Canvas"]
  C --> G["Satellite table<br/>HTML"]
```

1. Android location services deliver four streams: satellite status, position fixes, raw navigation messages and raw measurements.
2. Kotlin collects them, decodes broadcast ephemeris and almanac, keeps valid orbit data in an on-device SQLite database, downloads CelesTrak elements when online, and pushes JSON into the page with `evaluateJavascript` (`window.updateGnss` each update, `window.setOrbitData` when orbit data changes).
3. The page runs in a WebView. Its files are served from inside the APK at `https://appassets.androidplatform.net/assets/…` by `WebViewAssetLoader`, so no local web server is needed.
4. Cesium draws the 3D globe; a second Cesium viewer in 2D mode draws the local map. Plain canvas drawing handles the sky plot and signal bars.

Cesium and its Natural Earth imagery are bundled into the APK at build time. Online extras (Cesium ion imagery and terrain, cloud imagery, CelesTrak elements, catalog updates) sit on top and drop away cleanly offline.

| File | Role |
| --- | --- |
| `MainActivity.kt` | GNSS callbacks, JSON to the page, orbit-data push, settings bridge, window insets |
| `NavDecoders.kt` | GPS/QZSS LNAV and Galileo I/NAV decoders, time helpers (pure Kotlin) |
| `OrbitDb.kt` | SQLite orbit database, expiry purge, CelesTrak download |
| `GpElements.kt` | Two-line element parsing and constellation classification |
| `gnss.js` | GPS time, ephemeris/almanac/SGP4 propagation, signal naming and grouping |
| `index.html` | Cesium scenes, satellite matching, sky plot, signal bars, satellite table, settings |
| `satdb.js` / `satdb.json` | Satellite catalog, built-in and downloadable |
| `sgp4/satellite.min.js` | satellite.js SGP4 library |
| `build.yml` | GitHub Actions build |

## Inputs from Android

The app registers four callbacks on `LocationManager`, all delivered on the main thread, with the GPS provider at a 1-second interval.

| Source | Fields used | Rate |
| --- | --- | --- |
| `GnssStatus.Callback` | Constellation, SVID, azimuth, elevation, C/N0, used-in-fix, carrier frequency. One entry per signal, so a satellite tracked on two signals appears twice. | About 1 Hz |
| `LocationListener` | Latitude, longitude, ellipsoidal altitude, accuracy, speed, bearing, time; MSL altitude on Android 14+ | 1 Hz |
| `GnssNavigationMessage.Callback` | GPS and QZSS L1 C/A subframes, Galileo I/NAV pages (SVID + data bytes); GLONASS and BeiDou types are counted but not decoded | Per subframe / page |
| `GnssMeasurementsEvent.Callback` | Constellation, SVID, carrier frequency, signal code type, C/N0 | About 1 Hz |

Each snapshot sent to the page holds the satellite list, the latest measurements (only if under 3 seconds old), navigation-message counters and the position fix. Non-finite values are sent as 0. Orbit data is sent separately, only when it changes.

## Reference frames and time

All 3D geometry is done in WGS-84 Earth-centred, Earth-fixed (ECEF) coordinates, which is also Cesium's world frame.

- **ECEF.** Broadcast ephemeris produces ECEF directly. Geodetic positions convert with `Cesium.Cartesian3.fromDegrees(lon, lat, h)`.
- **Local ENU.** At the receiver, `Cesium.Transforms.eastNorthUpToFixedFrame(p)` gives a 4×4 matrix whose columns are the East, North and Up unit vectors. It turns azimuth/elevation directions into ECEF.
- **Heights.** Android's `getAltitude()` is height above the WGS-84 ellipsoid (HAE), the same reference Cesium uses. MSL altitude comes from `getMslAltitudeMeters()` on Android 14 and newer. Feet = metres × 3.28084.
- **GPS time.** All reference times are kept as absolute GPS seconds since the GPS epoch, from the device clock:

```math
t_{\mathrm{GPS}} = \frac{t_{\mathrm{UTC,ms}}}{1000} - 315\,964\,800 + 18, \qquad t_{\mathrm{sow}} = t_{\mathrm{GPS}} \bmod 604\,800
```

Here 315 964 800 is the Unix time of the GPS epoch (1980-01-06 00:00 UTC) and 18 is the current GPS−UTC leap-second offset, hard-coded. Galileo System Time is aligned to GPS time, so the same scale is used for Galileo.

- **Week numbers.** A seconds-of-week value from a message is placed in the week that puts it closest to now; truncated week numbers (10-bit GPS WN, 8-bit almanac WNa) are resolved to the full week nearest to now. Absolute times avoid any wrap-around problems, so almanacs that are days old still propagate correctly.
- **Earth-fixed vs inertial.** ECEF rotates with the Earth at ωE = 7.2921151467 × 10⁻⁵ rad/s. A position at one instant is correct in ECEF, but a path spanning hours must be drawn in an inertial frame (see [Orbit tracks](#orbit-tracks)).

## Satellite placement from azimuth and elevation

When a satellite has no orbit data at all (for example SBAS, or anything before the first CelesTrak download), the receiver's direction is used exactly and the range is chosen so the satellite lands on a sphere of its constellation's nominal orbit radius. These satellites get dashed lines.

Satellites with elevation ≤ 0, or with azimuth and elevation both 0 (no direction yet), are skipped.

1. Build the local unit direction from azimuth *az* and elevation *el*.
2. Rotate it to ECEF with the ENU matrix *M* at receiver position **p**, then normalise.
3. Intersect the ray with a sphere of radius *R* about Earth's centre and take the positive root.
4. Satellite position = **p** + ρ**d**.

```math
\mathbf{d}_{\mathrm{ENU}} = (\cos el\,\sin az,\; \cos el\,\cos az,\; \sin el), \qquad \mathbf{d} = M\,\mathbf{d}_{\mathrm{ENU}}
```

```math
|\mathbf{p} + \rho\,\mathbf{d}| = R \;\Rightarrow\; \rho = -(\mathbf{p}\cdot\mathbf{d}) + \sqrt{(\mathbf{p}\cdot\mathbf{d})^2 - |\mathbf{p}|^2 + R^2}
```

| Constellation | Nominal radius R (km) |
| --- | --- |
| GPS | 26 560 |
| GLONASS | 25 510 |
| Galileo | 29 600 |
| BeiDou MEO | 27 906 |
| BeiDou GEO/IGSO (PRN 1–10, 13, 16, 31, 38–40, 56, 59–63), SBAS, QZSS, NavIC | 42 164 |

Direction is as good as Android reports it, about 0.1°, which is roughly 40–70 km sideways at 20 000–40 000 km range. A check with WAAS at 125° W seen from Kennedy Space Center (az 244.0°, el 31.5°) placed the dot on the equator at 125.000° W, 0 m from truth.

## Navigation message decoding

`NavDecoders.kt` is pure Kotlin (no Android imports), so it is unit-tested on a desktop JVM.

### GPS and QZSS LNAV

`LnavDecoder` turns raw L1 C/A subframes into broadcast ephemeris, clock and almanac following IS-GPS-200. A subframe is accepted only if all 10 words pass parity.

1. **Unpack.** Android packs each 30-bit word into the low 30 bits of 4 bytes, most significant bit first: 40 bytes per 300-bit subframe.
2. **Undo inversion.** GPS inverts data bits D1–D24 when the previous word's last bit D30\* is 1. Chips differ in whether they already undid this, so both readings are tried; the one that passes parity wins.
3. **Word 1 (TLM).** The previous word's D29\* and D30\* are unknown, so all four combinations are tried. The word is accepted only with preamble `10001011` (0x8B) and matching parity.
4. **Words 2–10.** D29\* and D30\* are the previous word's last two bits. Six parity bits are recomputed and compared; one mismatch rejects the subframe.
5. **Identify.** Subframe ID = bits 50–52 (HOW bits 20–22).
6. **Ephemeris.** When subframes 2 and 3 from the same satellite carry the same IODE (subframe 2 bits 61–68, subframe 3 bits 271–278), the orbit fields below are extracted. Subframe 1 is attached when the low 8 bits of its IODC equal IODE.
7. **Almanac (GPS only).** Subframe 4–5 pages with data ID 1 and SV ID 1–32 carry one satellite's almanac each. Pages are held until subframe 5 page 25 (SV ID 51) supplies the almanac week WNa. Dummy pages (√A outside 5000–5300 m^½, or e > 0.05) are dropped.

Parity: each bit is the previous word's D29\* or D30\* XOR the parity (bit count mod 2) of selected data bits d1–d24.

| Parity bit | XOR of | Data bits d1–d24 |
| --- | --- | --- |
| D25 | D29\* | 1 2 3 5 6 10 11 12 13 14 17 18 20 23 |
| D26 | D30\* | 2 3 4 6 7 11 12 13 14 15 18 19 21 24 |
| D27 | D29\* | 1 3 4 5 7 8 12 13 14 15 16 19 20 22 |
| D28 | D30\* | 2 4 5 6 8 9 13 14 15 16 17 20 21 23 |
| D29 | D30\* | 1 3 5 6 7 9 10 14 15 16 17 18 21 22 24 |
| D30 | D29\* | 3 5 6 8 9 10 11 13 15 19 22 23 24 |

Fields are read from subframe bit positions 1–300 (30 per word, data in each word's first 24 bits). Signed fields are two's complement. Angles in semicircles are multiplied by π = 3.1415926535898, the GPS value of π.

**Subframe 1 (clock and health)**

| Parameter | Bits | Signed | Scale | Units |
| --- | --- | --- | --- | --- |
| Week number (mod 1024) | 61–70 | no | 1 | weeks |
| URA index | 73–76 | no | 1 | — |
| SV health | 77–82 | no | 1 | — |
| IODC | 83–84 + 211–218 | no | 1 | — |
| TGD | 197–204 | yes | 2⁻³¹ | s |
| toc | 219–234 | no | 2⁴ | s |
| af2 | 241–248 | yes | 2⁻⁵⁵ | s/s² |
| af1 | 249–264 | yes | 2⁻⁴³ | s/s |
| af0 | 271–292 | yes | 2⁻³¹ | s |

**Subframes 2 and 3 (ephemeris)**

| Parameter | Subframe | Bits | Signed | Scale | Units |
| --- | --- | --- | --- | --- | --- |
| Crs | 2 | 69–84 | yes | 2⁻⁵ | m |
| Δn | 2 | 91–106 | yes | 2⁻⁴³ | semicircles/s |
| M0 | 2 | 107–114 + 121–144 | yes | 2⁻³¹ | semicircles |
| Cuc | 2 | 151–166 | yes | 2⁻²⁹ | rad |
| e | 2 | 167–174 + 181–204 | no | 2⁻³³ | — |
| Cus | 2 | 211–226 | yes | 2⁻²⁹ | rad |
| √A | 2 | 227–234 + 241–264 | no | 2⁻¹⁹ | m^½ |
| toe | 2 | 271–286 | no | 2⁴ | s |
| Cic | 3 | 61–76 | yes | 2⁻²⁹ | rad |
| Ω0 | 3 | 77–84 + 91–114 | yes | 2⁻³¹ | semicircles |
| Cis | 3 | 121–136 | yes | 2⁻²⁹ | rad |
| i0 | 3 | 137–144 + 151–174 | yes | 2⁻³¹ | semicircles |
| Crc | 3 | 181–196 | yes | 2⁻⁵ | m |
| ω | 3 | 197–204 + 211–234 | yes | 2⁻³¹ | semicircles |
| Ω̇ | 3 | 241–264 | yes | 2⁻⁴³ | semicircles/s |
| IDOT | 3 | 279–292 | yes | 2⁻⁴³ | semicircles/s |

**Subframes 4–5 (almanac page)**

| Parameter | Bits | Signed | Scale | Units |
| --- | --- | --- | --- | --- |
| Data ID / SV ID | 61–62 / 63–68 | no | 1 | — |
| e | 69–84 | no | 2⁻²¹ | — |
| toa | 91–98 | no | 2¹² | s |
| δi (i = 0.30 + δi) | 99–114 | yes | 2⁻¹⁹ | semicircles |
| Ω̇ | 121–136 | yes | 2⁻³⁸ | semicircles/s |
| Health | 137–144 | no | 1 | — |
| √A | 151–174 | no | 2⁻¹¹ | m^½ |
| Ω0 | 181–204 | yes | 2⁻²³ | semicircles |
| ω | 211–234 | yes | 2⁻²³ | semicircles |
| M0 | 241–264 | yes | 2⁻²³ | semicircles |
| af0 | 271–278 + 290–292 | yes | 2⁻²⁰ | s |
| af1 | 279–289 | yes | 2⁻³⁸ | s/s |
| WNa (page 25, SV ID 51) | 77–84 | no | 1 | weeks mod 256 |

### Galileo I/NAV

`GalileoInavDecoder` decodes E1-B I/NAV pages.

1. **Unpack.** Android delivers one page per message: the even and odd page parts, 2 × 114 bits (sync and tail removed), packed MSB first into 29 bytes. Even part: even/odd (1), page type (1), data 1/2 (112). Odd part: even/odd (1), page type (1), data 2/2 (16), OSNMA (40), SAR (22), spare (2), CRC (24), SSP (8).
2. **Check.** CRC-24Q (polynomial 0x1864CFB, initial value 0) over bits 1–196 must equal bits 197–220. Alert pages (page type 1) are skipped.
3. **Assemble.** The 128-bit word = data 1/2 (112 bits) + data 2/2 (16 bits); word type = its first 6 bits.
4. **Ephemeris.** Word types 1–4 with the same IODnav form an ephemeris. Word type 5 provides E1-B signal health and data validity.

| Word | Parameter | Bits in word | Signed | Scale | Units |
| --- | --- | --- | --- | --- | --- |
| 1–4 | IODnav | 7–16 | no | 1 | — |
| 1 | toe | 17–30 | no | 60 | s |
| 1 | M0 | 31–62 | yes | 2⁻³¹ | semicircles |
| 1 | e | 63–94 | no | 2⁻³³ | — |
| 1 | √A | 95–126 | no | 2⁻¹⁹ | m^½ |
| 2 | Ω0 | 17–48 | yes | 2⁻³¹ | semicircles |
| 2 | i0 | 49–80 | yes | 2⁻³¹ | semicircles |
| 2 | ω | 81–112 | yes | 2⁻³¹ | semicircles |
| 2 | IDOT | 113–126 | yes | 2⁻⁴³ | semicircles/s |
| 3 | Ω̇ | 17–40 | yes | 2⁻⁴³ | semicircles/s |
| 3 | Δn | 41–56 | yes | 2⁻⁴³ | semicircles/s |
| 3 | Cuc, Cus | 57–72, 73–88 | yes | 2⁻²⁹ | rad |
| 3 | Crc, Crs | 89–104, 105–120 | yes | 2⁻⁵ | m |
| 4 | Cic, Cis | 23–38, 39–54 | yes | 2⁻²⁹ | rad |
| 4 | toc | 55–68 | no | 60 | s |
| 4 | af0 / af1 / af2 | 69–99 / 100–120 / 121–126 | yes | 2⁻³⁴ / 2⁻⁴⁶ / 2⁻⁵⁹ | s, s/s, s/s² |
| 5 | E1-B health, data validity | 70–71, 73 | no | 1 | — |

### Not decoded

GLONASS strings and BeiDou D1/D2 subframes are recognised (and listed in ⚙) but not decoded; those satellites use CelesTrak elements.

## Orbit propagation

### Broadcast ephemeris

`ephToEcef` in `gnss.js` computes a satellite's ECEF position at absolute GPS time *t* with the IS-GPS-200 user algorithm (identical for Galileo). Constants: μ = 3.986005 × 10¹⁴ m³/s² for GPS/QZSS, 3.986004418 × 10¹⁴ m³/s² for Galileo; ωE = 7.2921151467 × 10⁻⁵ rad/s.

Mean motion and anomaly (*t_oe* absolute, so no week wrap is needed):

```math
A = (\sqrt{A})^2, \quad n = \sqrt{\mu / A^3} + \Delta n, \quad t_k = t - t_{oe}, \quad M_k = M_0 + n\,t_k
```

Kepler's equation, solved by Newton iteration (at most 12 steps, stop when the step is under 10⁻¹³ rad), then true anomaly and argument of latitude:

```math
M_k = E_k - e\sin E_k, \qquad \nu_k = \mathrm{atan2}\left(\sqrt{1-e^2}\,\sin E_k,\; \cos E_k - e\right), \qquad \Phi_k = \nu_k + \omega
```

Second-harmonic corrections:

```math
u_k = \Phi_k + C_{us}\sin 2\Phi_k + C_{uc}\cos 2\Phi_k
```

```math
r_k = A(1 - e\cos E_k) + C_{rs}\sin 2\Phi_k + C_{rc}\cos 2\Phi_k
```

```math
i_k = i_0 + \dot{i}\,t_k + C_{is}\sin 2\Phi_k + C_{ic}\cos 2\Phi_k
```

Position in the orbital plane, longitude of the ascending node in the Earth-fixed frame (using toe's seconds of week, because Ω0 is referenced to the start of the GPS week), and rotation to ECEF:

```math
x' = r_k\cos u_k, \quad y' = r_k\sin u_k, \quad \Omega_k = \Omega_0 + (\dot{\Omega} - \omega_E)\,t_k - \omega_E\,t_{oe,\mathrm{sow}}
```

```math
x = x'\cos\Omega_k - y'\cos i_k\sin\Omega_k, \quad y = x'\sin\Omega_k + y'\cos i_k\cos\Omega_k, \quad z = y'\sin i_k
```

An ephemeris is used while |*t_k*| < 4 h. The nominal fit interval is 4 h (±2 h around toe); the wider window keeps drawing smooth as accuracy slowly degrades.

### Almanac

`almToEcef` uses the same Kepler solution without Δn, IDOT or harmonic corrections: *t_k* = *t* − *t_oa*, *u* = ν + ω, *r* = *A*(1 − *e* cos *E*), *i* fixed, and Ω = Ω0 + (Ω̇ − ωE) *t_k* − ωE *t_oa,sow*. An almanac is used while |*t_k*| < 14 days.

### CelesTrak elements (SGP4)

`gpEcef` propagates two-line element sets with satellite.js. SGP4 returns TEME (inertial) position in km; it is rotated to Earth-fixed coordinates by the Greenwich mean sidereal time (GMST) and converted to metres. Polar motion and the small TEME/PEF differences are ignored; they are far below what the globe can show.

Left out on purpose, since neither is visible at globe scale: satellite clock correction, and the light-time correction (the 67–86 ms signal travel time moves the satellite a few hundred metres along its orbit).

## Orbit tracks

Each track is one full orbit, drawn in the inertial frame frozen at the current instant, so it shows as a closed ellipse through the satellite.

Plotting raw ECEF positions over a whole orbit gives a twisted loop, because the Earth turns about 180° during one 12-hour GPS orbit. For broadcast ephemeris and almanac, each sampled point is rotated by the Earth rotation between now and that sample's time (Δt = sample time − now):

```math
x_I = x\cos(\omega_E\Delta t) - y\sin(\omega_E\Delta t), \quad y_I = x\sin(\omega_E\Delta t) + y\cos(\omega_E\Delta t), \quad z_I = z
```

At Δt = 0 the rotation is the identity, so the track passes exactly through the satellite's current ECEF position. For SGP4, every sample's inertial position is rotated with the GMST of *now* instead, which lands in the same frame.

- **Sampling.** Period T = 2π√(A³/μ) for broadcast data, 2π/n for SGP4 (about 11 h 58 min for GPS). 145 points run from −T/2 to +T/2.
- **Which satellites.** Every satellite shown on the globe that has a computed orbit (any source).
- **Redraw.** When the set of orbit sources changes, or every 10 minutes. Between redraws the Earth turns under the track by up to 2.5°.
- **Style.** Tracks use the constellation colour; GPS III tracks are gold and slightly wider.

| Check | Raw ECEF | Inertial-at-now |
| --- | --- | --- |
| Largest distance from the orbital plane | 26 214 km | 8 km (real perturbations) |
| Gap between track start and end | 470 km | 7.5 km |
| Track vs current satellite position | — | 0 m |

**GEO belt.** When an SBAS satellite is in view and not hidden, a yellow dashed ring of radius 42 164 km is drawn in the equatorial plane with 181 points. Geostationary orbits are fixed relative to the Earth, so the ring is the same in ECEF and inertial frames.

## Orbit database and sources

Every tracked satellite gets the best orbit available, in this order; only satellites with none fall back to nominal height.

| Priority | Source | Constellations | Accuracy | Kept until |
| --- | --- | --- | --- | --- |
| 1 | Broadcast ephemeris decoded on the tablet | GPS, QZSS (LNAV), Galileo (I/NAV) | About 1 m | toe + 4 h |
| 2 | Broadcast almanac decoded on the tablet | GPS | A few km | toa + 14 days |
| 3 | CelesTrak element sets, propagated with SGP4 | GPS, GLONASS, Galileo, BeiDou, QZSS, NavIC | About 1–few km | Epoch + 14 days |
| 4 | Nominal height along the measured direction | Anything else (e.g. SBAS) | Direction only | — |

**Database.** `OrbitDb.kt` is a SQLite file on the device with tables `eph`, `alm`, `gp` and `meta`, one row per satellite and no history. Each row stores its own expiry; a purge runs at start and every 10 minutes. A new ephemeris replaces the stored one only if its toe is newer (or its IOD changed); a new almanac only if its toa is newer. All writes and downloads run on one background thread, and the page receives the table contents whenever they change.

**CelesTrak.** The app downloads the `gnss` group in two-line format every 12 hours (hourly while none are stored, or on demand from ⚙), falling back to the per-constellation groups (`gps-ops`, `glo-ops`, `galileo`, `beidou`). Each line's checksum is verified (digits summed, `-` counts 1, mod 10), the epoch is decoded from line 1 columns 19–32, and the constellation comes from the object name (GPS/NAVSTAR, COSMOS/GLONASS, GSAT/GALILEO, BEIDOU/COMPASS, QZS/MICHIBIKI, IRNSS/NVS).

**Matching.** CelesTrak names don't carry Android's SVIDs (GLONASS has Cosmos numbers, Galileo GSAT numbers). So each tracked satellite without broadcast data is paired with the element set whose predicted direction from the receiver is closest to the measured azimuth/elevation: one-to-one, smallest angle first, within 3°. For GPS, the PRN in the object name is preferred when its direction also agrees. Pairing reruns every 15 seconds and whenever the orbit data changes.

## Signals: grouping, matching and naming

Satellite status reports each signal separately but without its code; raw measurements carry the code. `groupSats` in `gnss.js` merges both into one record per satellite with correctly named signals.

1. **Group** status entries by constellation and SVID. Direction comes from any entry with a non-zero azimuth or elevation; the satellite is "used" if any signal is; its strength is the strongest signal.
2. **Match** each raw measurement to a status entry with the same carrier frequency (within 0.5 MHz) and the closest C/N0, removing each entry once matched. This keeps the used-in-fix flag tied to the right signal when two share 1575.42 MHz.
3. **Name** matched signals from frequency plus code type; leftover status entries are named from frequency alone.
4. **Disambiguate** duplicates with no code information as "L1" and "L1 #2" rather than guessing.
5. **Flag** a satellite *multi-signal* (◎) when it has more than one signal. A separate *dual-frequency* flag needs signals on two bands; it never fires on an L1-only receiver such as the Tab S11.

| Constellation | Frequency (MHz) | Code type | Name |
| --- | --- | --- | --- |
| GPS, QZSS | 1575.42 | C | L1 C/A |
| GPS, QZSS | 1575.42 | L, S, X | L1C |
| QZSS | 1575.42 | Z | L1S |
| Galileo | 1575.42 | any | E1 |
| BeiDou | 1575.42 | any | B1C |
| BeiDou | 1561.098 | any | B1I |
| GLONASS | 1598–1606 | any | G1 |
| GPS / Galileo / BeiDou | 1176.45 | any | L5 / E5a / B2a |

On the Tab S11 this shows L1 C/A + L1C on GPS III satellites and B1I + B1C on BeiDou-3.

## Displays, filters and the satellite catalog

**Info box.** Position, altitude and used/in-view counts per constellation. It fades to 25% opacity after 5 seconds without a touch; any touch brings it back, and tapping it collapses it to one line.

**Sky plot.** A polar plot with north up and east right; distance from the centre is linear in zenith angle. Rings mark 0°, 30° and 60° elevation. Used satellites are filled dots; others are rings.

```math
r = R\,\frac{90 - el}{90}, \qquad x = c_x + r\sin az, \qquad y = c_y - r\cos az
```

**Signal bars.** One bar per signal, height proportional to C/N0 (capped at 55 dB-Hz), grouped by satellite and sorted by constellation then PRN. Signals used in the fix are solid; others are faded.

**Satellites table.** Catalog details plus live status, elevation, azimuth, C/N0, bands and the orbit source in use, with a summary of orbit sources above it.

**Filters.** The legend has eight groups: GPS III, older GPS, Galileo, GLONASS, BeiDou, QZSS, SBAS and NavIC. Hidden groups are saved on the device and apply to the globe, orbits, sky plot, signal bars and table. *All sats / Used only* is a separate toggle.

| Group | Colour |
| --- | --- |
| GPS III | Gold #FFC107 |
| GPS (older blocks) | Lime |
| Galileo | Dodger blue |
| GLONASS | Red |
| BeiDou | Lavender #B388FF |
| QZSS | Magenta |
| SBAS | Yellow |
| NavIC | Cyan |

**Catalog.** The built-in copy (version 2026-11-15) lists GPS by PRN, SVN, name, block, plane/slot and launch date; Galileo by PRN, GSAT number, name, type, status and launch date; BeiDou by PRN, name, orbit type, generation and launch date. GLONASS, QZSS, SBAS and NavIC get generic names. A GPS satellite is gold when its block starts with "III", which also covers future IIIF satellites.

**Catalog updates.** On start, every 6 hours and on reconnect, the app fetches `satdb.json` from the same GitHub branch it was built from. A download replaces the current catalog only if its `version` string is newer (ISO dates sort correctly as text). It is then cached, so the order of preference is downloaded, then cached, then built-in.

## Position, speed and the 2D map

**Marker height.** With 3D terrain loaded, "You" sits at your real ellipsoidal height, on the true ground. Without terrain, the globe surface is the bare ellipsoid, so the marker is placed at height 0 instead of floating about 1.7 km above it. At satellite distances this shifts line directions by under 0.01°.

**Altitude readout.** Metres HAE, plus feet MSL when Android provides MSL (Android 14+), otherwise feet HAE.

**Speed and heading.** Speed in mph = m/s × 2.236936, shown to one decimal below 10 mph. Heading appears when speed is at least 1 mph and a bearing exists, as an 8-point compass word plus degrees.

**Trail.** A point is added when you have moved more than the larger of 5 m and the reported accuracy. The last 600 points are kept, and the trail keeps growing while other tabs are open.

**2D map.** A second Cesium viewer in 2D mode, 255 × 172 px (172 × 120 in small windows).

- Starts at a 6 000 m camera height (city level) and recentres on every fix while following, keeping the current zoom.
- Drag or pinch stops following; ⌖ resumes it.
- **+** / **−** halve or double the camera height, clamped to 150 m–2 000 km, centred on you while following.
- The marker is an arrow rotated to the bearing when moving, otherwise a dot, with an accuracy circle of the reported radius.

| Map style | Source |
| --- | --- |
| Road map (default) | Bing Road, Cesium ion asset 4 |
| Aerial with labels | Bing, ion asset 3 |
| Aerial photos | Bing, ion asset 2 |
| Same as globe | Whatever the globe uses |
| OpenStreetMap | tile.openstreetmap.org |
| Offline, or no token for Bing | Built-in Natural Earth |

## Imagery and live clouds

The globe always starts from bundled imagery and adds online layers on top, so losing the connection never leaves a blank globe.

- **Base.** Cesium's Natural Earth II tiles, shipped in the APK.
- **Cesium ion.** With a token (saved only on the device), Bing Aerial, Aerial with labels or Road is layered on top. Optional Cesium World Terrain; once it reports ready, the marker switches to true ellipsoidal height.

**Clouds.** All cloud imagery comes from NASA GIBS's WMS service, which redistributes NOAA GOES and JMA Himawari full-disk images. Each 256 × 256 geographic tile is requested as a transparent PNG.

- *Infrared* uses Band 13 (10.3 µm clean infrared) from GOES-East, plus GOES-West and Himawari when wider coverage is on. It shows clouds day and night.
- *GeoColor* uses GOES-East and GOES-West GeoColor: natural colour by day, infrared by night. GIBS has no Himawari GeoColor.
- Imagery runs about 40 minutes behind real time.

**Overlap.** Each image covers only its satellite's disk: GOES-East about 156° W–6° E, GOES-West about 140° E–57° W, Himawari about 60° E–140° W. Layers stack Himawari, then GOES-West, then GOES-East on top. (An earlier version fetched GOES-East from NOAA NESDIS directly; that layer did not draw on the tablet, leaving only India to mid-South America covered.)

**Transparency.** In infrared, warm ground is dark and cold cloud tops are bright. Pixels close to black (threshold 0.32) become transparent and brightness is raised 1.3×, so only clouds show. A slider sets overall opacity from 0.2 to 1.

**Refresh.** Tile URLs carry a stamp that changes every 10 minutes, which forces new images. Layers are rebuilt every 10 minutes and on reconnect. After 12 failed tiles, settings shows a warning.

## Build and distribution

GitHub Actions builds an installable APK on every push to any branch, so nothing has to be installed on a desktop.

1. Check out the branch and unzip `gnss-globe-project.zip` if present (a tablet browser can upload files, not folders).
2. Set up JDK 17 and Gradle 8.11.1.
3. Download the latest Cesium release with `npm pack cesium` and copy its built files into the app's assets.
4. Run `assembleDebug`.
5. Upload the APK as `gnss-globe-<branch>-apk`, kept for 3 days.

| Branch | App ID | Name | Icon |
| --- | --- | --- | --- |
| `main` | com.moon.gnssglobe | GNSS Globe | Navy |
| Any other (e.g. `dev`) | com.moon.gnssglobe.dev | GNSS Globe Dev | Purple |

Because the IDs differ, both apps install side by side. The version code is the build's run number, and each build has its own branch's catalog URL built in.

Toolchain: Android Gradle Plugin 8.7.3, Kotlin 2.0.21, compile and target SDK 35, minimum SDK 26 (Android 8). Every build is signed with the same debug keystore stored in the repo, so new builds install over old ones.

## Verification and known limitations

| Check | Method | Result |
| --- | --- | --- |
| LNAV decoder | Kotlin JVM test: synthetic subframes 1–5 encoded with true parity, raw and pre-inverted, both polarities; one flipped bit | All ephemeris, clock and almanac fields recovered; corrupted subframe rejected; almanac held until its week arrives |
| Galileo I/NAV decoder | Kotlin JVM test: synthetic word types 1–5 with CRC-24Q; corrupted page; mismatched IODnav | All fields recovered; corruption rejected; mismatched IOD not combined |
| CelesTrak parser | Kotlin JVM test with six constellations, a bad checksum and junk lines | Correct constellations and epochs; bad data skipped |
| Android code | All Kotlin compiled against the Android 15 (API 35) `android.jar` | Compiles |
| Orbit propagation | Compared with an independent implementation of the same equations | Positions matched |
| Orbit tracks | Plane fit and closure of one period | 8 km off-plane, 7.5 km closure, 0 m at the satellite |
| GEO placement | WAAS at 125° W seen from Kennedy Space Center | 0 m from true position |
| CelesTrak matching | Headless browser, receiver at Kennedy Space Center: GLONASS, Galileo, BeiDou MEO and GEO, QZSS with ±0.2° direction noise | 12 of 12 paired correctly in each of three runs |
| Signal naming | Synthetic status and measurement sets | L1 C/A, L1C, B1I, B1C labelled correctly |
| Page | Headless Chrome with real Cesium at 1280 × 800 and 640 × 760 | All tabs render, no script errors |
| End to end | GitHub build installed on a Galaxy Tab S11 | Runs |

Note: the decoder tests use an encoder written from the same bit tables, so they prove internal consistency, parity and CRC handling rather than independent conformance to the ICDs.

Known limitations:

- Galileo I/NAV and QZSS decoding depend on the receiver passing those messages to apps.
- BeiDou and GLONASS navigation messages are not decoded on the device; those satellites use CelesTrak elements.
- Leap seconds are fixed at 18.
- No light-time correction (a few hundred metres).
- Satellites with no orbit data (SBAS, or before the first CelesTrak download) use nominal radii, about 0.1° direction precision.
- Catalog PRN assignments can go stale between updates.
- Cesium is not pinned to a version, so a future major release could break a build.
- The debug signing key is in a public repo; fine for personal sideloading, not for publishing.

## Sources

- [IS-GPS-200 interface specifications](https://www.gps.gov/technical/icwg/) — navigation message, parity, user algorithm
- [USCG NAVCEN GPS constellation status](https://navcen.uscg.gov/gps-constellation)
- [List of GPS satellites](https://en.wikipedia.org/wiki/List_of_GPS_satellites)
- [List of Galileo satellites](https://en.wikipedia.org/wiki/List_of_Galileo_satellites)
- [List of BeiDou satellites](https://wiki.krisyotam.com/content/wikipedia_en_all_nopic_2026-03/List_of_BeiDou_satellites)
- [CelesTrak current GP element sets](https://www.celestrak.org/NORAD/elements/)
- [NASA GIBS GOES-East Band 13](https://gibs-a.earthdata.nasa.gov/wmts/epsg3857/all/GOES-East_ABI_Band13_Clean_Infrared_v0_NRT_ZENJPEG/default/)
- [NASA GIBS GOES-West Band 13](https://gibs.earthdata.nasa.gov/wmts/epsg3857/nrt/GOES-West_ABI_Band13_Clean_Infrared_v0_NRT_ZENJPEG/default/)
- [NASA Earthdata: GeoColor imagery from GOES-East and GOES-West](https://earthdata.nasa.gov/news/feature-articles/nasa-worldview-adds-geocolor-imagery-from-joint-nasa-noaa-goes-east-goes-west)
- [NOAA NESDIS ABI Band 13 image service](https://satellitemaps.nesdis.noaa.gov/arcgis/rest/services/Most_Recent_ABI13/ImageServer/info/iteminfo?f=pjson)
- [Notebookcheck: Samsung Galaxy Tab S11 review](https://www.notebookcheck.net/A-superb-tablet-experience-with-caveats-Samsung-Galaxy-Tab-S11-review.1130795.0.html)
