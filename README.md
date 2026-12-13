# Ascensor 3D · Digital Twin Showcase `[WIP]`

> **Work in Progress (WIP):** This project is actively under development. The interactive 3D simulator, physical/electrical subassemblies, and documentation are evolving continuously.

Interactive 3D digital twin of a physical three-floor elevator scale model, built from real measurements in Blender and brought to the browser with real-time mechanics, custom shaders, and progressive WebGL path tracing.

- **Live experience (WIP):** [ascensor-3d.vercel.app](https://ascensor-3d.vercel.app/)
- **Direct 3D simulator (WIP):** [ascensor-3d.vercel.app/simulador](https://ascensor-3d.vercel.app/simulador)

> **Access note:** This repository documents the engineering process and architecture only. Source code, CAD/Blender files, and 3D assets remain private.

---

## Key Specifications

| Parameter | Value |
| --- | --- |
| Status | **Work in Progress (WIP)** |
| Structural tower | 2.0 m slotted black L-profile frame with leveling feet |
| Modeled components | 1,052 objects (Blender 5.1 master assembly) |
| Transmission | Lower gearmotor, 4 × 24-tooth sprockets, 387-link roller chain |
| Landings & leveling | 3 floors (`0`, `1`, `2`) with magnetic sensors & fixed floor magnets (`0.35 m`, `0.85 m`, `1.36 m`) |
| Electrical cabinet | Hinged enclosure, 272 mm DIN rail, 4-pole Schneider Acti9 iC60N main breaker |
| Interactive controls | Chrome thyssenkrupp floor station (PiP + 3D), 3D Verlet-cable inspection pendant (`NORM` / `INSP` + mechanical latching E-stop) |
| Rendering modes | Real-time PBR WebGL, procedural steel/grease shaders, additive flashlight with 3D shadows, live & still WebGL Path Tracing |

---

## Build Process

### 01 · Structural Frame & Guide Rails
Measured and assembled the 2-meter structural tower from slotted L-profiles, triangular corner gussets, diagonal crossbars, rubber leveling feet, and two vertical steel guide rails supporting the cabin guide shoes.

### 02 · Drive & Roller Chain Transmission
Built the lower L-bracket motor mount, gear reducer, four 24-tooth sprockets, and a closed 387-link instanced roller chain linked to the upper and lower cabin hooks so every millimeter of travel rotates the drive train synchronously.

### 03 · Floor Station, Sensors & Lubrication Model
Modeled the chrome thyssenkrupp floor station with backlit call buttons, green 7-segment floor display, and three cabin-mounted magnetic sensors aligned to the fixed floor magnets. Added a reduced thin-film Bingham grease model across both guide rails and four guide shoes conserving lubricant volume as the cabin travels.

### 04 · Electrical Cabinet & Inspection Pendant
Modeled the hinged electrical cabinet with its 272 mm DIN rail and 4-pole Schneider Acti9 iC60N breaker (with VisiTrip indicator and functional main power cutoff), paired with an independent 3D inspection pendant featuring Verlet flexible hose physics, mechanical push-to-latch / twist-to-release E-stop, `NORM`/`INSP` rotary selector, and momentary `UP`/`COM`/`DOWN` jog controls.

### 05 · Blender → WebGL Digital Twin
Authored the master assembly in Blender 5.1 with a custom Python add-on for simulation and automated GLB export with Meshopt quantization/compression. Built a responsive desktop and touch mobile web experience featuring:
- 8 guided camera views (including moving sensor and guide-rail close-ups)
- Full / Mechanical / Electrical assembly filters
- Real-time CAD exploded view (`Explode` slider)
- Synthesized Web Audio mechanical feedback (pushbuttons, rotary detent, breaker clunk, E-stop latch/pop, motor hum, and arrival relay)
- Studio / Workshop / Sunset / Night lighting presets and optional progressive GPU Ray/Path Tracing

---

## Currently In Progress

- Electrical cabinet internals (contactors, internal lining, and bundled wiring layout)
- Cable routing and physics for internal harnesses
- Ongoing mechanical, visual, and UX refinements across desktop and mobile

---

## License

Copyright © rafaa-sf. **All Rights Reserved.**  
No permission is granted to copy, modify, redistribute, or use the associated code, 3D models, textures, or assets.
