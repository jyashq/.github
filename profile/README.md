# JYAS

**Clean-room computational astronomy for Jyotisha.**

For decades, anyone building serious Jyotisha software hit the same tollbooth: the Swiss
Ephemeris, under AGPL or a paid professional licence. Want to publish an open research tool, a web app or a
permissively licensed library? Pay the gate, or let AGPL spread across your whole stack.

JYAS removes that choke point. The astronomical core is implemented from published foundations
(VSOP87, ELP-2000/82, IAU nutation, Meeus) and validated against NASA/JPL DE440s, under
**Apache-2.0**, with CI mechanically rejecting encumbered code.

## Repositories

- **[jyas-ephemeris](https://github.com/jyashq/jyas-ephemeris)**: planetary longitudes and speeds,
  the Moon and its nodes, seven ayanamsas (Lahiri by default), Placidus, equal and whole-sign
  houses, sunrise and sunset, and panchanga boundaries. Planets land within about one arcsecond of
  DE440s over 1900–2100. A pure standard-library Python core runs in production today; a Rust
  core, held to the same frozen golden vectors, is next.

Maintained by [@avikalpa](https://github.com/avikalpa).
