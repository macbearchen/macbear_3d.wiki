# Rendering Pipeline

Macbear 3D utilizes a modern, feature-rich rendering pipeline optimized for OpenGL ES 3.0 (via ANGLE).

## ⚙️ Render Context & Queue Management (`M3RenderContext`)

Instead of rendering entities immediately, the rendering engine processes scenes through **`M3RenderContext`**, which collects, culls, and categorizes draw calls:
1. **Frustum Culling**: Entities outside the camera frustum are culled.
2. **Queue Categorization & Auto-Batching**: Sub-meshes are distributed into specific queues based on material type and an **8-bit shader variant key** (alpha-test, normal-map, shadow-receive flags):
   - **`opaque`**: Opaque PBR and lit meshes. Sorted by variant key first (to batch GPU program switches), then front-to-back within each variant.
   - **`masked`**: Alpha-tested / cutout meshes (`M3AlphaMode.mask`), routed to dedicated masked shader programs (`programTextureMasked`, `programShadowMasked`, `programDepthMasked`) with `#define ENABLE_ALPHA_TEST`.
   - **`transparent`**: Blended transparent meshes, sorted back-to-front.
   - **`planarReflection`**: Surfaces configured for mirror reflections.
   - **`reflectionProbe`**: Objects receiving environment cubemap reflections.
   - **Automatic Batching (`M3RenderBatch`)**: Items sharing identical geometry, material, and shader variant key are automatically grouped into instanced batches using dynamic `M3InstanceBuffer` streaming.
3. **Execution & Blending Passes**:
   - **Depth Pre-Pass** *(optional)*: A depth-only draw of opaque + masked geometry that primes the depth buffer, enabling Early-Z to skip redundant fragment work in the full color pass.
   - **Main Color Pass**: Draws opaque, masked, and transparent queues in order.
   - **Depth of Field (DoF) Pass** *(optional)*: Fullscreen pass (`M3DofPass`, `Dof.es3.frag`) executed in HDR space before bloom and tonemapping. Samples color and depth buffers using a 16-sample Vogel disk convolution with bilateral depth weighting.
   - **Bloom Pass** *(optional)*: Bright-pass extraction (`BrightPass.es3.frag`) and 5-tap Gaussian separable ping-pong blur (`Blur.es3.frag`).
   - **Composite / Tonemap Pass**: Merges HDR scene color and bloom, applying tonemapping curves (Reinhard, ACES Filmic, Uncharted 2, Grayscale, Khronos PBR Neutral) and exposure control.
   - **FXAA Pass** *(optional)*: Applies Fast Approximate Anti-Aliasing (`M3FxaaPass`, `FXAA.es3.frag`) on the composite buffer before final screen presentation.
   - **Reflection Pass**: A secondary pass using specialized shaders (`M3ProgramSkyboxReflect`, `M3ProgramMirror`) to blend environmental and planar reflections on top of base geometry with customized depth/blending states.
   - **Optimization**: Capture and rendering passes for planar reflections and reflection probes are executed conditionally only if there are active objects in the queues needing them. Probes leverage `excludeEntities` set filtering directly during `prepareRenderQueue` to prevent self-reflection without post-cull queue mutation.
4. **Per-Frame Statistics**: `M3RenderContext.prepareRenderQueue` accumulates `submeshes`, `maskedSubmeshes`, `normalmapSubmeshes`, `occlusionSubmeshes`, `visiblePointLights`/`totalPointLights`, and `visibleSpotLights`/`totalSpotLights` counters, alongside `batchDrawCalls` in `M3RenderStats` for the debug overlay.

## 🚀 GPU Instanced Rendering (`M3InstancedMesh` & `M3InstanceBuffer`)

Macbear 3D features high-performance hardware GPU instancing via OpenGL ES 3.0:
- **`M3InstancedMesh`**: Dedicated entity class representing multiple instances of a geometry. Manages per-instance transform matrices (3x4 affine layout: `instModelRow0..2`, locations 7–9) and optional per-instance RGBA colors (`instColor`, location 10) in a dynamic `Float32List`.
- **Dynamic `M3InstanceBuffer`**: A unified dynamic GPU buffer with 16-float stride that streams instance transforms and colors to the GPU.
- **Draw Call Efficiency**: Dispatches `drawElementsInstanced` / `drawArraysInstanced` with VAO attribute divisors set to 1, rendering tens of thousands of dynamic instances in a single GPU draw call.
- **Automatic Auto-Batching**: Normal individual `M3Mesh` instances that share identical geometry and material are automatically batched into an `M3InstanceBuffer` pass during render queue preparation without requiring manual mesh instancing setup.

## 🎨 Material System (`M3Material`)

The material system defines how surfaces interact with light. Key properties include:
- **Diffuse**: Base color or texture (`diffuseTexture`).
- **Normal Map** (`normalTexture`): Tangent-space normal map texture. When set, the render queue records the mesh in `normalmapSubmeshes` and the shader variant key sets the `NORMAL_MAP` bit, selecting a program variant with `#define ENABLE_NORMAL_MAP`. Scale is controlled by `normalScale`.
- **ORM Texture** (`ormTexture`): Packed Occlusion (R), Roughness (G), Metallic (B) texture bound to `GL_TEXTURE5` as `SamplerORM`. Modulates PBR GGX/Smith, Fresnel, and ambient-occlusion terms.
- **Occlusion Strength** (`occlusionStrength`): Controls the AO blend factor sent as `uParamPBR.w`. At `1.0` the ORM occlusion channel is applied at full strength; at `0.0` AO is disabled. The global `renderEngine.options.useOcclusion` toggle overrides this to `0.0`.
- **Metallic / Roughness**: PBR micro-facet parameters (also modulated by the ORM texture).
- **Alpha Mode** (`alphaMode`): `opaque`, `blend`, or `mask`. Masked meshes go into the dedicated masked queue.
- **Alpha Cutoff** (`alphaCutoff`): Threshold for `ENABLE_ALPHA_TEST` discard (default `0.5`).
- **Double-Sided** (`doubleSided`): Disables face culling during draw; parsed automatically from glTF.
- **Specular / Shininess**: Traditional Blinn-Phong parameters for non-PBR materials.
- **Reflection**: Strength of the environmental reflection.

## ✨ Physically Based Rendering (PBR), IBL & Normal Mapping

The engine implements Standard PBR for realistic material behavior:
- **Energy Conservation**: Materials don't reflect more light than they receive.
- **Image Based Lighting (IBL)**: Uses environment maps (Cubemaps) for ambient lighting and reflections based on the skybox.
- **Microfacet Model (GGX/Smith)**: Accurately simulates surface variations using metallic and roughness parameters, optionally modulated by the ORM packed texture.
- **ORM Texture Sampling**: In `PixelFS.es3.glsl` via `ShadeLitFactor`, the shader samples `SamplerORM` and applies:
  - `R` channel → Ambient Occlusion: `occlusion = clamp(1.0 + occlusionStrength * (orm.r - 1.0))` applied to diffuse and IBL ambient terms.
  - `G` channel → Roughness multiplied by `uParamPBR.y`.
  - `B` channel → Metallic multiplied by `uParamPBR.x`.
- **Separate Directional Light Color** (`uLightColor`): Decoupled from surface diffuse for correct linear-colorspace PBR energy conservation.
- **sRGB Color Space Pipeline**:
  - glTF diffuse and baseColor textures are automatically loaded with `isSRGB: true`.
  - Compressed ASTC textures map to `COMPRESSED_SRGB8_ALPHA8_ASTC_*` and standard textures to `GL_SRGB8_ALPHA8`, ensuring hardware-accelerated sRGB-to-linear conversion upon texture sampling.
  - Linear PBR calculations in `PixelFS.es3.glsl` receive pre-linearized diffuse colors directly, eliminating redundant manual gamma decoding in fragment shaders.
- **Tangent-Space Normal Mapping**: When `material.normalTexture` is set and `renderEngine.options.useNormalMap` is `true`:
  1. The geometry provides per-vertex tangent vectors (computed in `M3Geom` / `M3GltfGeom`).
  2. The vertex shader constructs a `mat3` TBN matrix (Tangent, Bitangent, Normal in world space). Double-sided rendering appropriately aligns tangent and bitangent orientations.
  3. The fragment shader reads `SamplerNormalMap`, unpacks the tangent-space normal, and multiplies by the TBN matrix to produce the world-space shading normal used in all lighting calculations.

## 💡 Lighting System (Directional, Point & Spot Lights)

Macbear 3D features a robust dynamic lighting system supporting directional, localized point lights, and focused spotlights:
- **World-Space Lighting Calculations**: All lighting calculations (specular, diffuse, attenuation, and fog) are executed in **world space** (`vWorldPos`, `vWorldNormal`, `uEyePos`), eliminating `uInvObjScale` transformation artifacts and simplifying vertex-to-fragment pipelines.
- **Directional Light**: The scene contains a primary directional light (`M3DirectionalLight` accessible via `M3Scene.dirLight`) representing a distant light source (e.g., the sun). It supports Cascaded Shadow Mapping (CSM) for high-quality shadows.
- **Point Lights**: Supports up to **8 point lights** (`M3PointLight` in `M3Scene.pointLights`) for localized illumination (e.g., bulbs, fires, torches).
- **Spot Lights**: Supports up to **8 spotlights** (`M3SpotLight` in `M3Scene.spotLights`) with directional cone illumination, inner/outer cutoffs, and attenuation (e.g., flashlights, searchlights, headlights).
- **Light Frustum Culling**: In `M3Camera`, point lights are tested by bounding sphere (`isPointLightVisible`), and spotlights are tested by cone corner plane separation (`isSpotLightVisible`). Off-screen lights are culled during queue preparation to save CPU/GPU cycles.
- **Unified Light Uniforms**: Light counts are packed into `uLightCounts` (`uniform2iv`) and uploaded alongside pre-multiplied color intensity (`color * intensity`) and atlas shadow slot indices.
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

## 🌫️ Fog Effect (`M3Fog`) & Atmospheric Scattering

The engine provides a built-in depth-based fog system configured via the **`M3Fog`** class:
- **Camera-Facing Depth Fog**: Computes standard distance-based fog blending using near/far planes.
- **Forward Sun Glow & Scattering**: Enhanced in `FogFS.es3.glsl` with forward sun scattering (`pow5(dot(V, uLightDir))`) providing realistic atmospheric glow when looking towards the directional light source.
- **Light Factor Modulation**: Fog colors dynamically reflect scene ambient and directional light illumination (`scene.ambient + scene.dirLight.color * 0.35`).
- **Configurable Settings**: Customizable color, plane fog, and max depth range.
- **Custom Clip Planes**: Supports custom bounding planes (e.g., opposite water surface normal) to enable realistic underwater tinting/shading during refraction rendering passes.
- **Implementation**: Managed via the type-safe `M3FogShader` mixin wrapper, applying `FogFS.es3.glsl` logic.

## 🌊 Water Effects & Planar Reflections

Water rendering is fully integrated into the rendering pipeline:
- **Dual-Layer Normal Flow**: Simulates complex moving water surfaces using animated UV translations of two normal map layers.
- **Procedural Normal Map**: High-quality tileable water normal maps can be generated at runtime using `M3Texture.createWaterNormalMap(...)` with ridged Perlin noise and domain warping.
- **Shoreline Contact Foam**: Contact foam at water borders using scene depth texture comparisons, blended with surging wave splash animations (`enableFoam`, `foamDistance`, `foamFalloff`, `foamIntensity`, `foamColor`).
- **Edge Distortion Reduction**: Depth-based refraction fade (`edgeDistortionDistance`) eliminates edge bleeding / ghosting artifacts near coastlines.
- **Reflection & Refraction**: Uses custom planar render targets to generate reflection/refraction textures. Supports customizable render scaling (`setRenderScale`) for reflection/refraction passes to optimize performance.
- **Scene Depth Binding**: Scene depth texture is bound to texture unit 7 for real-time contact foam and refraction depth evaluations.
- **Oblique Clipping**: Automatically aligns custom clip planes to prevent rendering unwanted geometry above/below the water surface.
- **TBN Calculations**: Computes custom tangent-space matrices (`setTBN`) in vertex/pixel shaders for accurate wave light distortion.
- **Water Specular Highlights**: Blinn-Phong specular term (`ENABLE_WATER_SPECULAR`) adds realistic sun glints on the water surface. Uses `uLightColor` (directional light color) and `uLightDir` for the half-vector calculation: `sf = pow(clamp(dot(H, N), 0.0, 1.0), 120.0)`. Enabled by default.

## 🌟 HDR Rendering Pipeline

All intermediate render targets are allocated as **`RGBA16F`** (half-float HDR) so that lighting calculations stay in a true linear colour space end-to-end:

| Target | Format | Mipmaps | Depth | Scale |
|---|---|---|---|---|
| `scene` | RGBA16F | ✗ | ✓ | 1.0× |
| `mirror` | RGBA8 | ✓ | ✓ | 0.5× |
| `reflection` | RGBA8 | ✗ | ✓ | 0.5× |
| `refraction` | RGBA8 | ✗ | ✓ | 0.5× |
| `bloom_ping` | RGBA16F | ✗ | ✗ | 0.5× |
| `bloom_pong` | RGBA16F | ✗ | ✗ | 0.5× |
| `composite` | RGBA16F | ✗ | ✗ | 1.0× |
| `ldr_post` | RGBA8 | ✗ | ✗ | 1.0× |
| `fxaa` | RGBA8 | ✗ | ✗ | 1.0× |

Tonemapping and gamma correction happen **only** in the final stage (Composite or Fullscreen pass), never in the per-material fragment shaders.

## 🌸 Post-Processing Pipeline (`M3BloomPass`, `M3CompositePass`, `M3FxaaPass`)

Post-processing passes operate on the HDR scene render target and are orchestrated via `M3ScenePass` and `M3PostProcess`:

1. **BrightPass** (`post/BrightPass.es3.frag`) — extracts highlights from the HDR scene target using Rec. 709 relative luminance with UE4-style quadratic soft-knee thresholding (`uThreshold`, `uSoftKnee`). Result is stored in `bloom_ping`.
2. **Gaussian Blur ping-pong** (`post/Blur.es3.frag`) — runs multiple separable blur passes between `bloom_ping` ↔ `bloom_pong`. Each pass uses a 5-tap linear-sampled 9-tap Gaussian kernel controlled by `uTexelSize` and `uDirection`.
3. **Composite / Fullscreen Pass**:
   - When Bloom is enabled: `Composite` (`post/Composite.es3.frag`) additively blends blurred bloom (`bloom_pong`, unit 1) onto the HDR scene (`scene`, unit 0).
   - When Bloom is disabled: `Fullscreen` (`post/Fullscreen.es3.frag`) samples the HDR scene directly.
   - Both passes apply unified exposure scaling, tonemapping curve, and power-2.2 gamma encoding.
   - If FXAA is enabled, output renders into the intermediate LDR target `ldr_post`. Otherwise, it renders directly to the default framebuffer.
4. **FXAA Anti-Aliasing** (`post/FXAA.es3.frag` via `M3FxaaPass`):
   - Fast Approximate Anti-Aliasing post-process pass using luminance-based edge detection and sub-pixel antialiasing blending.
   - When `useFxaa` is true, reads from `ldr_post` and renders the final anti-aliased image directly to the default framebuffer.

```
Scene (RGBA16F) ──▶ BrightPass ──▶ bloom_ping
      │                                │
      │                       ◀── BlurH ◀── BlurV (N passes)
      ▼                                │
Composite / Fullscreen ◀───────────────┘
  (Tonemap + Gamma)
      │
      ├── (useFxaa == false) ──▶ Screen Framebuffer
      │
      └── (useFxaa == true)  ──▶ ldr_post (RGBA8) ──▶ FXAA ──▶ Screen Framebuffer
```

### 🎨 Tonemapping Curves (`M3TonemapMode`)
Tonemapping operators are unified in `post/glsl/Tonemap.es3.glsl`:
- **`none` (0)**: Clamped linear exposure pass (`clamp(color * uExposure, 0.0, 1.0)`).
- **`reinhard` (1)**: Classic Reinhard curve ($x / (1 + x)$).
- **`aces` (2)**: ACES Filmic curve (Narkowicz fit).
- **`filmic` (3)**: Uncharted 2 Filmic curve with white point scaling.
- **`grayscale` (4)**: ACES tonemapped luminance via Rec. 709 coefficients.
- **`khrPbrNeutral` (5)**: Official Khronos PBR Neutral tonemapper (`KHR_materials_pbrNeutral`) preserving color saturation and highlight detail without hue shifting. Default in `M3RenderOptions`.

**`M3PostProcess` static API** (0.12.0):
- `drawBrightPass(srcTex, {threshold, softKnee})` — runs the bright-pass filter.
- `drawBlur(srcTex, dirX, dirY)` — runs one separable blur step; call twice (horizontal then vertical) per iteration.
- `drawComposite(sceneTex, bloomTex, {bloomIntensity, tonemapMode, exposure})` — final composite with tonemap and gamma.
- `drawFullscreen(tex, {program?, tonemapMode, exposure})` — fullscreen blit with tonemap and gamma.
- `drawFxaa(srcTex)` — runs FXAA edge-detection anti-aliasing pass.

## 🌉 Shader Management

Shaders are written in **GLSL** (`.glsl` files under `lib/src/shaders/`) and compiled/bound through a modular design:
1. **GLSL Source**: Written in standard ES3 GLSL (e.g., `PixelFS.es3.glsl`, `SkinningVS.es3.glsl`, `FogFS.es3.glsl`, `ShadowFS.es3.glsl`, `ShadowVS.es3.glsl`).
2. **Build Runner**: `dart run build_runner build` generates Dart-embedded bindings (`.g.dart`).
3. **Type-Safe Uniform Wrappers**: Dedicated, type-safe Dart mixin wrappers (`M3FogShader`, `M3LightingShader`, `M3ShadowShader`, and `M3WaterShader` under `lib/src/program/shader/`) encapsulate WebGL uniform bindings, matrix transformations (e.g. TBN, Fog plane transforms), and uniform value setters.
4. **GPU Programs**: Streamlined subclasses of `M3Program` (e.g., `M3ProgramLighting`, `M3ProgramShadowmap`, `M3ProgramShadowCSM`, `M3ProgramWater`, `M3ProgramWaterCSM`) compile shader pairs and mix in the required shader wrappers to bind and execute draw calls.
5. **Dynamic Variant Compilation**: Program variants are compiled with `#define` flags injected before the GLSL source:
   - `ENABLE_NORMAL_MAP` — per-pixel tangent-space normal mapping.
   - `ENABLE_ALPHA_TEST` — masked face cutout (used by `programTextureMasked`, `programShadowMasked`, `programUnlitMasked`).
   - `ENABLE_SHADOW_MAP` / `ENABLE_SHADOW_CSM_VS` / `ENABLE_SHADOW_CSM_FS` — shadow variants.
   - `ENABLE_WATER_SPECULAR` — Blinn-Phong highlights on water (enabled by default).
   - `ENABLE_POINT_LIGHTS` / `ENABLE_SPOT_LIGHTS` — multi-light variants.

**Post-process shaders** (no `#define` variants, compiled once):
- `post/BrightPass.es3.frag` — HDR bright-pass / high-pass filter.
- `post/Blur.es3.frag` — separable Gaussian blur.
- `post/Composite.es3.frag` — additive HDR composite + sRGB gamma encode (with `Tonemap.es3.glsl`).
- `post/Fullscreen.es3.frag` — simple fullscreen blit with gamma encode (with `Tonemap.es3.glsl`).
- `post/FXAA.es3.frag` — Fast Approximate Anti-Aliasing filter.
- `post/glsl/Tonemap.es3.glsl` — modular tonemapping functions appended to Composite & Fullscreen shaders.

### Standard GPU Programs:
- `M3ProgramLighting` (uses `M3LightingShader`, `M3FogShader`): Main program for lit/unlit materials with fog.
- `M3ProgramLightingNormalMap`: Variant of `M3ProgramLighting` compiled with `ENABLE_NORMAL_MAP` for tangent-space normal mapping.
- `M3ProgramSimpleLighting`: Dedicated Gouraud-shaded program for untextured geometries (`SimpleLighting.es3.frag/.vert`).
- `M3ProgramShadow` (uses `M3ShadowShader`): Base shadow shader; implemented by `M3ProgramShadowmap` (single shadow map) and `M3ProgramShadowCSM` (Cascaded Shadow Maps).
- `M3ProgramWater` (uses `M3WaterShader`, `M3FogShader`): Dedicated water render program integrating reflection, refraction, wave flow, and specular. Supports CSM via `M3ProgramWaterCSM`.
- `programTextureMasked` / `programShadowMasked` / `programUnlitMasked`: Masked face cutout variants compiled with `ENABLE_ALPHA_TEST`.
- `M3ProgramSkinning`: Handles vertex skinning for skeletal animations.
- `M3ProgramSkybox`: Renders the environment map.
- `M3ProgramExternalOES`: Renders video textures.
- `programBrightPass` / `programBlur` / `programComposite` / `programFxaa`: Post-process programs managed by `M3PostProcess` for the HDR bloom, tonemapping, and FXAA pipeline.

### Default Resource Textures (`M3Resources`):
| Name | Size | Content |
|---|---|---|
| `texWhite` | 1×1 | White (diffuse default) |
| `texBlack` | 1×1 | Black |
| `texDefaultNormal` | 1×1 | Flat normal (0.5, 0.5, 1.0) |
| `texDefaultORM` | 1×1 | White (AO=1, Roughness=1, Metallic=0) |
| `texDefaultCubemap` | — | 1×1 cubemap fallback |

---
[[Core Architecture]] | [[Geometry and Meshes]]
