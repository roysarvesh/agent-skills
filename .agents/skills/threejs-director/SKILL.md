---
name: threejs-director
description: Rules for Three.js WebGL scenes — rim/edge lighting, glassmorphism/liquid-glass shaders, environment reflections, 60 FPS lock, and post-processing bloom.
---
# Three.js Director — 3D & Shader Lighting

## Core Rules
1. **60 FPS Lock**: Use fixed-timestep or deterministic `t = frame / 60` for rendering; avoid heavy per-frame allocations in `render()`.
2. **Lighting**:
   - Key light (soft directional/area) + cool/warm **rim/edge light** (`DirectionalLight` or `SpotLight` behind subject) to separate silhouettes from dark backgrounds.
   - Subtle environment map (`PMREMGenerator` / `RoomEnvironment`) for realistic specular reflections.
3. **Liquid Glass / Frosted UI**:
   - `MeshPhysicalMaterial` with `transmission`, `roughness: 0.08–0.2`, `ior: 1.45–1.52`, `thickness`, and crisp specular highlights.
4. **Post-Processing**:
   - `EffectComposer` + `UnrealBloomPass` with high threshold (`0.85+`) and low strength (`0.25–0.45`) so only intentional emissive accents glow—never wash out text.
5. **Color Management**: `renderer.outputColorSpace = THREE.SRGBColorSpace` and `ACESFilmicToneMapping`.