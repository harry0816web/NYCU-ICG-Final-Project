# NYCU Introduction to Computer Graphics — Final Project

Final project for **Introduction to Computer Graphics** at National Yang Ming Chiao Tung University: a real-time OpenGL cinematic that combines skeletal animation, a scripted camera system, geometry-shader effects, and custom particle systems.

## Highlights

| Component | What it does |
| --- | --- |
| **Skeletal animation** | Loads and plays bone animation from FBX models |
| **Cinematic director** | Script-driven timeline controlling camera angles, actor motion, and event triggers |
| **Geometry-shader effects** | Explode, rain, burning, motion blur, and shockwave effects |
| **Particle systems** | Custom rain, energy beams, and shockwave rings |

### What I learned
The modern OpenGL pipeline end to end — vertex/geometry/fragment shaders, skeletal animation, and building reusable particle and effect systems.

> Build instructions and a full source-tree breakdown are in [`src/README.md`](src/README.md). Built with CMake; dependencies live under `extern/`.
