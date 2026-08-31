# Roadmap

## Done

- ~~Better truck design~~ — shipped in [v0.2.0](v0.2.0-Release): chunky
  monster-truck tires, elevated cab, roll cage, front grille.
- ~~Flip use cases~~ — shipped in [v0.3.0](v0.3.0-Release): Hills and
  Offroad now generate real launch-ramp features, and crash detection
  reliably catches a bad landing or a genuine stall instead of leaving the
  truck frozen with no feedback.

## Still open

- **More realistic suspension** — the current spring constraints are fairly
  stiff, so wheel travel over bumps isn't very visible. A visual suspension
  rod was tried in v0.2.0 and removed (didn't look good). A suspension
  *softening* attempt was also tried in v0.3.0 and reverted — it caused
  traction loss and stalls on rough terrain. The physics tuning itself is
  still unaddressed.
- **Offroad difficulty curve** — Offroad is deliberately the hard mode and
  crashes fairly often by design, but the exact curve (how quickly terrain
  roughness ramps up) is a feel/taste call that could still use tuning.

See [v0.3.0](v0.3.0-Release), [v0.2.0](v0.2.0-Release), and
[v1 — First Release](v1-First-Release) for what's already shipped.
