# Welcome to the Macbear 3D Wiki

> **"OpenGL can. I will."**
> 「OpenGL 能, 我來。」

**Macbear 3D** is a lightweight, high-performance 3D rendering engine built specifically for **Flutter**, leveraging the power of **OpenGL ES 3.0 (via ANGLE)**. It provides close-to-metal access with powerful high-level abstractions for modern mobile and web applications.

## 🌟 Key Features

### 🎨 Advanced Rendering
- **Cascaded Shadow Maps (CSM)**: Professional-grade shadow rendering with atlas-based mapping, featuring advanced **Hardware-Accelerated PCF** (up to 5x5 filtering).
- **PBR & IBL**: Standard Physically Based Rendering and Image Based Lighting, including packed **ORM texture** support (Occlusion/Roughness/Metallic in a single texture, `M3Material.ormTexture`) and **hardware sRGB color space conversion** (`GL_SRGB8_ALPHA8` and ASTC sRGB) for mathematically accurate linear-space lighting calculations.
- **Tangent-Space Normal Mapping**: Full per-pixel normal mapping — geometry computes TBN tangent vectors; fragment shader samples `SamplerNormalMap` for high-fidelity surface detail on any mesh.
- **Dynamic Shader Variant System**: 8-bit variant keys (alpha-test, normal-map, shadow-receive) sort the render queue to minimize GPU program switches per frame.
- **Depth Pre-Pass**: Optional Early-Z depth pass reduces overdraw and improves performance on complex scenes.
- **Dynamic Lighting**: 1 Directional Light, up to 8 Point Lights, and up to 8 **Spotlights** (`M3SpotLight`) with cone angles, direction vectors, and attenuation.
- **Double-Sided & Masked (Cutout) Materials**: Automatic cull-face management for double-sided geometry and alpha-tested cutout rendering with configurable `alphaCutoff`.
- **Video Textures**: Hardware-accelerated video playback as textures via `ExternalOES` support.
- **Skinned Mesh & Skeleton Animation**: Rigged models and complex animations in vertex shaders.
- **Animation Transitions**: Native cross-fading support for smooth blending.
- **Skybox & Environment Mapping**: Immersive backgrounds and reflections.
- **Water Specular Highlights**: Blinn-Phong specular highlights on the water surface, driven by the scene directional light (`uLightColor`).
- **HDR Rendering Pipeline**: All render targets (scene, bloom, composite) use `RGBA16F` — lighting stays in linear space throughout; tonemapping is deferred to the final composite or fullscreen pass.
- **Bloom Post-Processing**: Physically-based bloom via `M3BloomPass` + `M3CompositePass`: UE4-style soft-knee bright-pass (Rec. 709 luminance), 5-tap Gaussian separable blur, and additive linear→sRGB composite.
- **FXAA Anti-Aliasing (`M3FxaaPass`)**: High-performance Fast Approximate Anti-Aliasing post-process pass (`FXAA.es3.frag`) with luma edge detection and sub-pixel antialiasing blending.
- **Configurable Tonemapping & Exposure**: Unified color grading curves via `M3TonemapMode` (None, Reinhard, ACES Filmic, Uncharted 2 Filmic, Grayscale, and Khronos PBR Neutral `KHR_materials_pbrNeutral`) with adjustable exposure scalar.

### ✍️ Dynamic 3D Geometry
- **Native 3D Text Generation**: Custom TTF Parser and Ear-clipping Triangulation with hole support.
- **Procedural & Tiled Terrains**: Real-time terrain generation via `M3TiledTerrain` with dynamic LOD (32x32 -> 16x16 -> 8x8 -> 4x4) and seam stitching across adjacent tile boundaries.
- **Mesh Manipulation**: Procedural geometry for Cube, Sphere, Torus, Cylinder, Capsule, Custom Lines (`M3LineGeom`), etc.

### ⚙️ Engine Internals
- **Scene Graph Architecture**: Entity-Component inspired transform hierarchy.
- **Integrated Physics**: Abstract M3PhysicsEngine integration with **rapier_physics** for asynchronous simulation.
- **BVH Support**: Native parser for Biovision Hierarchy (.bvh) motion capture data.
- **glTF 2.0 Ready**: Standardized model loading with support for materials and skins.

## 📖 Navigation

- [[Getting Started]]
- [[Core Architecture]]
- [[Rendering Pipeline]]
- [[Geometry and Meshes]]
- [[Physics and Animation]]
- [[Input and Interactions]]

---

## 🚀 Why Macbear 3D?

This project solves the "3D bottleneck" in Flutter by providing:
1. **Zero-Overhead Interop**: Direct OpenGL binding via `flutter_angle`.
2. **Mathematical Precision**: Powered by `vector_math`.
3. **Developer Experience**: A declarative approach to 3D scenes.
