# Virtual Wind Tunnel — Airfoil CFD

An interactive, in-browser **computational fluid dynamics** sandbox for aerodynamics.
Drop a wing into a virtual wind tunnel, change the angle of attack, and watch real
fluid physics develop around it — circulation, wake turbulence, and flow separation.

Open `index.html` in any modern browser. No build step, no dependencies, no network —
it's a single self-contained file.

## What it does

- **Live fluid solver.** Flow is computed with the **lattice-Boltzmann method**
  (D2Q9 lattice, BGK collision) stepped ~10× per animation frame — this is an
  actual Navier–Stokes-equivalent solver running in real time, not a canned animation.
- **Live NACA airfoil.** The wing is a NACA 4-digit section generated on the fly from
  the thickness and camber sliders, rasterized onto the lattice and rotated to the set
  angle of attack. No-slip is enforced by bounce-back at the surface.
- **Aerodynamic forces.** Lift and drag coefficients (C_L, C_D, L/D) are measured
  directly from momentum exchange at the wing surface and shown live.
- **Lift curve.** A C_L-vs-α plot traces as you sweep the angle of attack, so the lift
  slope and the stall break reveal themselves.

## Controls

| Group | What it changes |
|-------|-----------------|
| Angle of attack | Pitches the wing from −18° to +18° |
| Airspeed | Free-stream velocity (lattice units) |
| Viscosity | Lower viscosity → higher Reynolds number → more turbulent, vortex-shedding flow |
| Thickness / Camber / Chord | The NACA section geometry (e.g. NACA 2412) |
| Visualization | Vorticity, flow speed, or pressure field |
| Streamlines | Overlay of advected tracer particles |
| Presets | Cruise · Stall · Thin racer · High-lift |

## A note on the numbers

Values are reported in **lattice units** at a low, insect-to-model-scale Reynolds
number. The *trends* are the real physics — lift rising with angle of attack, drag
rising faster, the L/D collapse at the stall — rather than the absolute magnitudes you'd
measure on a full-scale aircraft.
