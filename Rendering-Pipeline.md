# Rendering Pipeline

Macbear 3D utilizes a modern, feature-rich rendering pipeline optimized for OpenGL ES 3.0 (via ANGLE).

## ⚙️ Render Context & Queue Management (`M3RenderContext`)

Instead of rendering entities immediately, the rendering engine processes scenes through **`M3RenderContext`**, which collects, culls, and categorizes draw calls:
1. **Frustum Culling**: Entities outside the camera frustum are culled.
2. **Queue Categorization**: Sub-meshes are distributed into specific queues based on material types:
   - **`opaque`**: Opaque PBR and lit meshes, sorted front-to-back.
   - **`unlit`**: Unlit textures (e.g., video textures using External OES shaders).
   - **`transparent`**: Blended transparent meshes, sorted back-to-front.
   - **`planarReflection`**: Surfaces configured for mirror reflections.
   - **`reflectionProbe`**: Objects receiving environment cubemap reflections.
3. **Execution & Blending Passes**:
   - **Main Pass**: Draws opaque, unlit, and transparent queues in order.
   - **Reflection Pass**: A secondary pass using specialized shaders (`M3ProgramSkyboxReflect`, `M3ProgramMirror`) to blend environmental and planar reflections on top of base geometry with customized depth/blending states.
   - **Optimization**: Capture and rendering passes for planar reflections and reflection probes are executed conditionally only if there are active objects in the queues needing them.

## 🎨 Material System (`M3Material`)

The material system defines how surfaces interact with light. Key properties include:
- **Diffuse**: Base color or texture (`texDiffuse`).
- **Metallic**: Strength of the metallic effect (PBR).
- **Roughness**: Surface microfacet roughness (PBR).
- **Specular**: Color and intensity of highlights.
- **Shininess**: Glossiness factor for traditional Blinn-Phong shading.
- **Reflection**: Strength of the environmental reflection.

## ✨ Physically Based Rendering (PBR) & IBL

The engine implements Standard PBR for realistic material behavior:
- **Energy Conservation**: Materials don't reflect more light than they receive.
- **Image Based Lighting (IBL)**: Uses environment maps (Cubemaps) for ambient lighting and reflections based on the skybox.
- **Microfacet Model**: Accurately simulates surface variations using metallic and roughness maps.

## 🌑 Cascaded Shadow Maps (CSM)

To eliminate perspective aliasing in large environments, Macbear 3D uses **Cascaded Shadow Maps**:
- **Multipass Depth**: Renders multiple sub-frustums into a single shadow atlas.
- **Atlas-based Mapping**: Efficiently packs multiple shadow levels (up to 4 cascades) for different distances.
- **Advanced PCF**: Supports multiple Percentage Closer Filtering (PCF) modes for high-quality soft shadows.

### Shadow Quality & PCF Modes
The engine provides four levels of shadow filtering to balance performance and quality:
1. **Mode 0 (None)**: Hard shadows with single depth comparison.
2. **Mode 1 (Default)**: Optimized 4-tap rotated grid PCF.
3. **Mode 2 (3x3 Grid)**: 9-tap grid PCF for smoother penumbra.
4. **Mode 3 (5x5 Grid)**: 25-tap grid PCF for professional-grade soft shadows.

### Hardware Acceleration
Macbear 3D leverages **WebGL 2.0 / ES 3.0** hardware features to accelerate shadow sampling:
- **`sampler2DShadow`**: Uses specialized shadow samplers in GLSL.
- **`COMPARE_REF_TO_TEXTURE`**: Enables hardware-level depth comparison and 2x2 bilinear PCF filtering in a single texture fetch, significantly improving both performance and visual smoothness.

## 🎥 Video Textures

Hardware-accelerated video rendering is supported via a specialized bridge:
- **External OES**: Uses `M3ProgramExternalOES` to sample from hardware video decoders without copying data to standard textures.
- **M3VideoBridge**: Provides a seamless interface for `video_player` integration into the 3D scene.

## 🌉 Shader Management

Shaders are written in **GLSL** and managed via a custom bridge:
1. **GLSL Source**: Located in `lib/src/shaders/`.
2. **Build Runner**: `dart run build_runner build` generates Dart bridge classes.
3. **Type-Safe Uniforms**: Generated code provides type-safe access to uniform locations.

### Standard Shaders:
- `M3ProgramLighting`: The main shader for lit scenes with PBR support.
- `M3ProgramSkinning`: Extension for skeletal animations.
- `M3ProgramSkybox`: Specialized shader for environment maps.
- `M3ProgramExternalOES`: Used for video textures (YUV to RGB conversion).

---
[[Core Architecture]] | [[Geometry and Meshes]]
