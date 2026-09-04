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

## 💡 Lighting System (Directional, Point & Spot Lights)

Macbear 3D features a robust dynamic lighting system supporting directional, localized point lights, and focused spotlights:
- **Directional Light**: The scene contains a primary directional light (`M3DirectionalLight` accessible via `M3Scene.dirLight`) representing a distant light source (e.g., the sun). It supports Cascaded Shadow Mapping (CSM) for high-quality shadows.
- **Point Lights**: Supports up to **8 point lights** (`M3PointLight` in `M3Scene.pointLights`) for localized illumination (e.g., bulbs, fires, torches).
- **Spot Lights**: Supports up to **8 spotlights** (`M3SpotLight` in `M3Scene.spotLights`) with directional cone illumination, inner/outer cutoffs, and attenuation (e.g., flashlights, searchlights, headlights).
- **UE4 Attenuation Formula**: Light attenuation uses Unreal Engine 4's windowed inverse-square formula (optimized in shader using squared distance and range) for realistic and smooth falloff.
- **Data Packing**: Point and spot light matrices/vectors are packed efficiently via `M3SpotLightManager` into GPU uniform arrays (`uSpotLights[8]`, `uSpotLightCount`).
- **Visual Helpers**: Built-in visual helpers: `drawBulb()` / `drawHelper()` for point lights and cone mesh helpers for spotlights.

## 🌑 Shadow Mapping (CSM & Spot Shadows)

To eliminate perspective aliasing and deliver realistic shadows, Macbear 3D provides robust shadow rendering:
- **Cascaded Shadow Maps (CSM)**: Renders multiple sub-frustums into a single shadow atlas for directional light, packing up to 4 cascades for different distance ranges.
- **Spot Light Shadow Mapping**: Supports dedicated perspective shadow mapping for spotlights (`ENABLE_SPOT_SHADOW`).
- **Shared PCF Kernel**: A shared, parameterized Percentage Closer Filtering routine (`ComputeShadowPCF`) in `ShadowFS.es3.glsl` services both directional CSM and spot shadows using CPU pre-computed texel sizes (`ShadowmapTexelSize`, `SpotShadowmapTexelSize`).

### Shadow Quality & PCF Modes
The engine provides four levels of shadow filtering to balance performance and quality:
1. **Mode 0 (None)**: Hard shadows with single depth comparison.
2. **Mode 1 (Default)**: Optimized 4-tap rotated grid PCF.
3. **Mode 2 (3x3 Grid)**: 9-tap grid PCF for smoother penumbra.
4. **Mode 3 (5x5 Grid)**: 25-tap grid PCF for professional-grade soft shadows.

### Hardware Acceleration
Macbear 3D leverages **WebGL 2.0 / ES 3.0** hardware features to accelerate shadow sampling:
- **`sampler2DShadow`**: Uses specialized shadow samplers in GLSL (`SamplerShadowmap`, `SamplerSpotShadowmap`).
- **`COMPARE_REF_TO_TEXTURE`**: Enables hardware-level depth comparison and 2x2 bilinear PCF filtering in a single texture fetch, significantly improving both performance and visual smoothness.

## 🎥 Video Textures

Hardware-accelerated video rendering is supported via a specialized bridge:
- **External OES**: Uses `M3ProgramExternalOES` to sample from hardware video decoders without copying data to standard textures.
- **M3VideoBridge**: Provides a seamless interface for `video_player` integration into the 3D scene.

## 🌫️ Fog Effect (`M3Fog`)

The engine provides a built-in depth-based fog system configured via the **`M3Fog`** class:
- **Camera-Facing Depth Fog**: Computes standard distance-based fog blending using near/far planes.
- **Configurable Settings**: Customizable color and max depth range.
- **Custom Clip Planes**: Supports custom bounding planes (e.g., opposite water surface normal) to enable realistic underwater tinting/shading during refraction rendering passes.
- **Implementation**: Managed via the type-safe `M3FogShader` mixin wrapper, applying `FogFS.es3.glsl` logic.

## 🌊 Water Effects & Planar Reflections

Water rendering is fully integrated into the rendering pipeline:
- **Dual-Layer Normal Flow**: Simulates complex moving water surfaces using animated UV translations of two normal map layers.
- **Procedural Normal Map**: High-quality tileable water normal maps can be generated at runtime using `M3Texture.createWaterNormalMap(...)` with ridged Perlin noise and domain warping.
- **Reflection & Refraction**: Uses custom planar render targets to generate reflection/refraction textures. Supports customizable render scaling (`setRenderScale`) for reflection/refraction passes to optimize performance.
- **Oblique Clipping**: Automatically aligns custom clip planes to prevent rendering unwanted geometry above/below the water surface.
- **TBN Calculations**: Computes custom tangent-space matrices (`setTBN`) in vertex/pixel shaders for accurate wave light distortion.

## 🌉 Shader Management

Shaders are written in **GLSL** (`.glsl` files under `lib/src/shaders/`) and compiled/bound through a modular design:
1. **GLSL Source**: Written in standard ES3 GLSL (e.g., `PixelFS.es3.glsl`, `SkinningVS.es3.glsl`, `FogFS.es3.glsl`, `ShadowFS.es3.glsl`, `ShadowVS.es3.glsl`).
2. **Build Runner**: `dart run build_runner build` generates Dart-embedded bindings (`.g.dart`).
3. **Type-Safe Uniform Wrappers**: Dedicated, type-safe Dart mixin wrappers (`M3FogShader`, `M3LightingShader`, `M3ShadowShader`, and `M3WaterShader` under `lib/src/program/shader/`) encapsulate WebGL uniform bindings, matrix transformations (e.g. TBN, Fog plane transforms), and uniform value setters.
4. **GPU Programs**: Streamlined subclasses of `M3Program` (e.g., `M3ProgramLighting`, `M3ProgramShadowmap`, `M3ProgramShadowCSM`, `M3ProgramWater`, `M3ProgramWaterCSM`) compile shader pairs and mix in the required shader wrappers to bind and execute draw calls.

### Standard GPU Programs:
- `M3ProgramLighting` (uses `M3LightingShader`, `M3FogShader`): Main program for lit/unlit materials with fog.
- `M3ProgramShadow` (uses `M3ShadowShader`): Base shadow shader; implemented by `M3ProgramShadowmap` (single shadow map) and `M3ProgramShadowCSM` (Cascaded Shadow Maps).
- `M3ProgramWater` (uses `M3WaterShader`, `M3FogShader`): Dedicated water render program integrating reflection, refraction, and wave flow. Supports CSM via `M3ProgramWaterCSM`.
- `M3ProgramSkinning`: Handles vertex skinning for skeletal animations.
- `M3ProgramSkybox`: Renders the environment map.
- `M3ProgramExternalOES`: Renders video textures.

---
[[Core Architecture]] | [[Geometry and Meshes]]
