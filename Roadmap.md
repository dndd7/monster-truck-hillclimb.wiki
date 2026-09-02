# Roadmap

## Done

- ~~Better truck design~~ — shipped in [v0.2.0](v0.2.0-Release), then
  redesigned again in [v0.4.0](v0.4.0-Release) into a proper angled pickup
  silhouette with fender arches, a flame decal, and a roof light bar.
- ~~Flip use cases~~ — shipped in [v0.3.0](v0.3.0-Release): Hills and
  Offroad now generate real launch-ramp features, and crash detection
  reliably catches a bad landing or a genuine stall instead of leaving the
  truck frozen with no feedback.
- ~~Visual suspension system~~ — shipped in [v0.4.0](v0.4.0-Release):
  heavy-duty coil-over shocks and control arms, correctly mounted from the
  frame down to the wheel hub. Decoration only — see below for the physics
  side of "suspension."
- ~~NOS boost~~ — shipped in [v0.4.0](v0.4.0-Release): spacebar/on-screen
  boost with an exhaust flame, a fuel meter, and a clean lockout at empty.

## Still open

- **Suspension physics feel** — the spring constraints are still fairly
  stiff, so real wheel travel over bumps isn't very visible, independent of
  how the suspension now looks. A stiffness/damping *softening* attempt was
  tried in v0.3.0 and reverted — it caused traction loss and stalls on rough
  terrain. Tuning this without breaking traction is still unaddressed.
- **Offroad difficulty curve** — Offroad is deliberately the hard mode and
  crashes fairly often by design, but the exact curve (how quickly terrain
  roughness ramps up) is a feel/taste call that could still use tuning.

See [v0.4.0](v0.4.0-Release), [v0.3.0](v0.3.0-Release),
[v0.2.0](v0.2.0-Release), and [v1 — First Release](v1-First-Release) for
what's already shipped.
