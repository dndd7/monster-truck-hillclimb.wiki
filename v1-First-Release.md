# v1 — First Release

![Monster truck driving over procedurally generated hills](v1-screenshot.png)

The first playable version of the game: a monster truck with real rigid-body
suspension physics, driving over endless procedurally generated hilly
terrain.

## What's in v1

- **Chassis + wheels** as separate Matter.js bodies connected by spring
  constraints, so the truck has genuine (if fairly stiff) suspension travel
  rather than a rigidly pinned axle.
- **4WD driving** via bounded motor torque on both wheels — right arrow (or
  the on-screen ▶ button) drives forward, left arrow (◀) reverses.
- **Mid-air tilt control** — hold either direction while airborne to rotate
  the truck for landing.
- **Procedurally generated terrain** built from a sum of sine waves that gets
  rougher the further you drive, rendered as many small convex ground
  segments so physics collision always matches what's drawn.
- **Crash detection** — flipping the truck onto its roof and staying there
  ends the run, with a retry screen and distance tracking.
- Deployed automatically to GitHub Pages on every push via GitHub Actions.

See the [Home](Home) page for the live link and repo, and the
[Roadmap](Roadmap) for what's planned next.
