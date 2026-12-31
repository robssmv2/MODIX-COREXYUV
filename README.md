# MODIX COREXYUV

## [▶ Launch the interactive simulator](https://robssmv2.github.io/MODIX-COREXYUV/)

Runs directly in your browser — no download or installation required. Drag either the blue T0 or orange T1 extruder in the machine view to move it in both axes; belt paths, motor readouts and sliders update together at the selected simulated speed. Toggle **Belt movement arrows** to see the direction of material travel on each moving straight belt leg. Arrows reflect tangential motion relative to the fixed machine frame and disappear on stationary legs.

Engineering concept for converting a Modix BIG-180X (1800 mm X, 600 mm Y, 600 mm Z) to dual independent CoreXY gantries with Klipper.

## Files

- [CoreXYUV_Belt_Simulator.html](CoreXYUV_Belt_Simulator.html) — offline four-belt motion simulator, live belt lengths and motor rotations. Set marker spacing to 250 cm or 25 cm for a denser view. Export a self-contained HTML copy, routing SVG, length CSV or pulley-center CSV.
- [MODIX_COREXYUV_Mount_and_Idler_Drawings.pdf](MODIX_COREXYUV_Mount_and_Idler_Drawings.pdf) — four-sheet A3 engineering concept: routing plan, fixed and moving pulley axes, NEMA 23 motor faceplates and supported output shaft cartridges, idler yokes and belt planes.
- [CoreXYUV_Pulley_Centers.csv](CoreXYUV_Pulley_Centers.csv) — 24 pulley axes derived from the default simulator geometry. The moving axes use the example pose X=400, Y=200, U=1400, V=400 with local offsets included.

## Design baseline

- Two 600 mm transverse crossbeams traveling on the 1800 mm longitudinal rails.
- Four stationary NEMA 23 XY motors; two motors per gantry.
- Four 15 mm 2GT belts on four distinct 25 mm-spaced planes.
- 32T motor pulleys, 30 mm candidate idler pitch-line diameters.
- Estimated cut lengths 6.251–6.431 m, including 200 mm clamp tails.

**Not fabrication-ready:** The planar routing has been checked for constant geometric belt length and the intended motor displacement relationships. Frame dimensions and mounts are provisional; verify pulley wrap, shafts, bearing loads, solid-part interference, belt allowable bend radius and actual Modix geometry before machining or purchasing hardware. The supported shaft cartridge concept keeps the B and C motor bodies outside the stacked belt corridors. The simulator is a mathematical model, not firmware or a machine controller.
