# 懸索橋氣動彈性顫振模擬 (bridge-flutter)

Single-file educational simulation of suspension-bridge aeroelastic flutter.
No external dependencies; open `index.html` in a browser.

## Model

Two-degree-of-freedom deck-section model (heave `h` + pitch `α`) per unit
bridge length, with quasi-steady aerodynamic lift/moment:

- `m·ḧ + 2ζ_h ω_h m·ḣ + m ω_h² h = L`
- `I·α̈ + 2ζ_α ω_α I·α̇ + I ω_α² α = M`
- Effective angle of attack `α_eff = α − ḣ/U`; lift slope `C_Lα`, moment
  slope `C_Mα`, and a torsional aerodynamic-damping coefficient `c_ṁ`
  (positive = bluff section with negative aero damping, e.g. Tacoma Narrows'
  plate girders; negative = streamlined section).

Integration is RK4. Stability comes from the eigenvalues of the 4×4 state
matrix (characteristic polynomial via Faddeev–LeVerrier, roots via
Durand–Kerner): the dominant growth rate σ, flutter frequency, and the
critical flutter wind speed (bisection on σ = 0) are shown live.

Presets: 1940 Tacoma Narrows (calibrated so U_cr ≈ 19 m/s, the collapse-day
wind speed), a generic box girder, and a modern streamlined deck
(U_cr ≈ 50 m/s). Sliders cover wind speed, deck width, mass, inertia,
heave/pitch frequencies (stiffness), damping ratios, and aero coefficients.

## Caveats (also stated on-page)

- Quasi-steady aerodynamics, **not** wind-tunnel Scanlan flutter derivatives
  H_i\*/A_i\*; real design requires section-model wind-tunnel tests.
- Linear model: amplitude growth is unbounded; |α| ≳ 30° is outside validity.
- Single section / single mode pair; no multi-mode, buffeting, vortex-induced
  vibration, or cable coupling.
- Tacoma parameters are order-of-magnitude calibration, not a reconstruction.

Educational simulation only — not for real bridge design or safety assessment.

## Tests

`node ~/workspace/tests-tmp/test-bridge-flutter.js` (jsdom; checks eigenvalue
frequencies/damping at U = 0, critical speeds of presets, growth/decay sign,
RK4 amplitude behaviour, and sensitivity to damping/stiffness/mass).
Core model is exposed as `window.__app`.
