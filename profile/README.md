# JYAS

Open tooling for computational jyotisha, built in Rust.

The problem this org exists to solve: serious astronomical computation for jyotisha has one
practical gate, the Swiss Ephemeris and its AGPL / paid dual license. The plan here is an
independent, permissively licensed alternative built from public-domain and BSD foundations
(JPL ephemerides, IAU algorithms), so astro software can be built and shipped without that
choke point.

## Roadmap

- `jyas-ephemeris` — an Apache-2.0 Rust ephemeris crate for the jyotisha subset: ecliptic
  longitudes and speeds, ayanamsha, mean/true nodes, whole-sign and equal houses,
  sunrise/sunset. WASM-friendly. In development.

Maintained by [@avikalpa](https://github.com/avikalpa).
