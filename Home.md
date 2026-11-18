Welcome to the **GNSS Globe** wiki.

GNSS Globe is an Android app that shows a tablet's own GNSS receiver output as a live 3D picture: your position, a line to every satellite in view, orbit tracks for every constellation, a sky plot, signal bars and a satellite table. See the [README](https://github.com/moonpatel23/gnss-globe#readme) for features, installation and the build workflow.

## Pages

- **[[Algorithm Description]]** — how the app works, with the maths:
  - architecture and Android inputs
  - reference frames and GPS time
  - placing satellites from azimuth/elevation
  - GPS LNAV and Galileo I/NAV decoding (parity, CRC, bit layouts, scale factors)
  - orbit propagation from ephemeris, almanac and CelesTrak (SGP4)
  - orbit tracks in the inertial frame
  - the on-device orbit database
  - signal naming, displays, 2D map, imagery and clouds
  - build, verification and known limitations

## Quick reference

| Topic | Value |
| --- | --- |
| Orbit source priority | Broadcast ephemeris → GPS almanac → CelesTrak (SGP4) → nominal height |
| Ephemeris kept | toe + 4 h |
| Almanac and CelesTrak kept | 14 days |
| CelesTrak refresh | every 12 h when online |
| Cloud imagery | NASA GIBS (GOES-East/West, Himawari), every 10 min |
| Satellite catalog | `satdb.json` in the repo; bump `"version"` after editing |

