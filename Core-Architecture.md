# Core Architecture

Macbear 3D follows a scene-graph architecture with a robust central engine managing the lifecycle and rendering.

## 🏗 Key Components

### `M3AppEngine` (Singleton)
The `M3AppEngine` is the heart of the application. It manages:
- **Initialization**: Sets up the ANGLE context and `FlutterAngleTexture`.
- **Main Loop**: Uses a Flutter Ticker to drive the update and render cycles.
- **Scene Management**: Handles scene switching and lifecycle.
- **Resource Management**: Integrates with `M3ResourceManager`.
- **Input Routing**: Dispatches touch and keyboard events to the active scene.

### `M3RenderEngine`
Responsible for the actual OpenGL ES commands:
- **Viewport Management**: Handles device pixel ratio and resizing.
- **Rendering Passes**: High-level methods for shadow mapping, scene rendering, and 2D overlays.
- **Performance Stats**: Tracks vertices, triangles, and draw calls.

### `M3Scene`
An abstract base class for defining your 3D world:
- **Camera & Lights**: Every scene has a camera, a primary directional light (`dirLight`) with shadow support, up to 8 point lights (`pointLights`), and up to 8 spotlights (`spotLights` with `initSpotLights()`).
- **Entity Management**: A collection of `M3Entity` objects.
- **Update Logic**: Overridable `update(double delta)` for frame-by-frame logic.
- **Rendering Hooks**: Methods to draw debug geometry (`renderDebug`), helpers like bounding boxes/lights (`renderHelper`), 2D overlays (`render2D`), and custom Flutter UI (`buildUI`).

### `M3Entity` & `Transform`
- **Entity**: A node in the scene that has a `M3Mesh` and can dynamically query its associated `M3ReflectionProbe` (registered in `M3RenderEngine.probes`).
- **Transform**: Manages position, rotation (as `Quaternion`), and scale. It maintains the hierarchical world matrix.
- **Bounding Volumes**: Automatic calculation of AABB and Bounding Spheres for frustum culling.

## 🔄 The Life of a Frame

1. **Ticker Update**: Flutter signals a new frame.
2. **Input Processing**: Input events are updated.
3. **Physics Step**: `M3PhysicsEngine` simulates the next step (interpolated for smoothness).
4. **Scene Update**: `activeScene.update()` is called for custom logic.
5. **Render Shadow Map**: A depth-only pass for shadow casting lights.
6. **Render Scene**:
   - Frustum Culling.
   - Solid pass (with PBR/IBL if enabled).
   - Reflection pass (additive).
7. **Render 2D**: Sprites, text, and custom UI overlays.
8. **Present**: `signalNewFrameAvailable()` informs Flutter the frame is ready.

## 📝 Logging (`M3Log`)

For developer convenience, the library includes a built-in static logger, `M3Log`, designed for formatted console diagnostics during development:
- **Color-Coded Levels**: Levels include info, debug, warning, error, system, and highlight, each outputting with a unique ANSI color.
- **Silent in Release**: Automatically logs only when in `kDebugMode` to avoid performance overhead in production.

---
[[Getting Started]] | [[Rendering Pipeline]]
