# Rendering Pipeline

Macbear 3D utilizes a modern, feature-rich rendering pipeline optimized for **OpenGL ES 3.0** (via ANGLE).

## 🎨 Material System (`M3Material`)

The material system defines how surfaces interact with light. Key properties include:
- **Diffuse**: Base color or texture (`texDiffuse`).
- **Metallic**: Strength of the metallic effect (PBR).
- **Roughness**: Surface microfacet roughness (PBR).
- **Specular**: Color and intensity of highlights.
- **Shininess**: Glossiness factor for traditional Blinn-Phong shading.
- **Reflection**: Strength of the environmental reflection.
- **Matte Utility**: Use `mtr.setMatte()` to quickly configure a non-reflective, diffuse-only material.

## ✨ Physically Based Rendering (PBR) & IBL

The engine implements Standard PBR for realistic material behavior, with optimized rendering passes:
- **Energy Conservation**: Materials don't reflect more light than they receive.
- **Opaque Pass Control**: `scene.render(bOnlyOpaque: true)` allows rendering only solid objects, useful for depth-pre-passes or specific optimizations.
- **Image Based Lighting (IBL)**: Uses environment maps (Cubemaps) to provide realistic ambient lighting and reflections based on the skybox.
- **Microfacet Model**: Accurately simulates surface variations using metallic and roughness maps.

## 🌑 Cascaded Shadow Maps (CSM)

To eliminate perspective aliasing in large environments, Macbear 3D uses **Cascaded Shadow Maps**:
- **Multipass Depth**: Renders multiple views of the scene from the light's perspective.
- **Sub-frustum Alignment**: Automatically adjusts shadow resolution for objects closer to the camera.
- **Smooth PCF**: Implementation of Percentage Closer Filtering for soft shadow edges.

## 🌉 Shader Management

Shaders are written in **GLSL** and managed via a custom bridge:
1. **GLSL Source**: Located in `lib/src/shaders/`.
2. **Build Runner**: `dart run build_runner build` parses GLSL and generates Dart classes.
3. **Type-Safe Uniforms**: Generated code provides type-safe access to uniform locations (e.g., `prog.uniformLightPosition`).

### Standard Shaders:
- `M3ProgramLighting`: The main shader for lit scenes with PBR support.
- `M3ProgramSkinning`: Extension for skeletal animations.
- `M3ProgramSkybox`: Specialized shader for environment maps.
- `M3ProgramExternalOES`: Used for hardware-accelerated textures (like video).

---
[[Core Architecture]] | [[Geometry and Meshes]]
