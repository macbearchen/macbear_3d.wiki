# Physics and Animation

Macbear 3D integrates high-performance physics engines and a robust skeletal animation system.

## ⚙️ Physics Engine

The engine uses a **plug-in architecture** that decouples simulation from rendering. The abstract `M3PhysicsEngine` interface allows any backend to be swapped in without changing scene code.

### Architecture

| Layer | Class | Role |
|---|---|---|
| Interface | `M3PhysicsEngine` | Abstract contract for any backend |
| System | `M3PhysicsSystem` | Fixed-step update loop, state interpolation, entity binding |
| Scene | `M3Scene.physicsSystem` | Per-scene physics world |
| Entity | `M3Entity.rigidBody` | Links a render entity to a physics body |

### Backend: Rapier (`M3RapierPhysicsEngine`)

The default physics backend wraps **[Rapier](https://rapier.rs/)** via the `rapier_physics` package — a high-performance Rust physics engine compiled to WebAssembly:
- **Fixed Timestep Simulation**: Steps at `1/60 s` with a cap of 3 sub-steps per frame to prevent spiral-of-death.
- **State Interpolation**: Smooths visual positions between physics steps to prevent jitter.
- **Gravity**: Defaults to `(0, 0, −9.81)` (Z-up convention), configurable on init.
- **Null Backend**: `M3NoPhysicsEngine` can be used for scenes that don't require physics.
- **Web Support (WASM)**: Web builds require copying `rapier.js` and `rapier_ffi.wasm` to your project's `web/` directory so the WebAssembly runner can resolve them at runtime.

### Rigid Body Types (`M3RigidBodyDesc`)

| Type | Description |
|---|---|
| `M3RigidBodyDesc.dynamic()` | Fully simulated; affected by gravity and forces |
| `M3RigidBodyDesc.fixed()` | Static; immovable (e.g., ground, walls) |
| `M3RigidBodyDesc.kinematicPositionBased()` | Moved by setting position directly (no forces) |
| `M3RigidBodyDesc.kinematicVelocityBased()` | Moved by setting velocity directly |

Additional descriptor properties: `position`, `rotation`, `linearVelocity`, `angularVelocity`, `linearDamping`, `angularDamping`, `canSleep`, `ccdEnabled`.

### Collider Shapes (`M3ColliderDesc`)

| Shape | Factory |
|---|---|
| Box (half-extents) | `M3ColliderDesc.cuboid(hx, hy, hz)` |
| Sphere | `M3ColliderDesc.ball(radius)` |
| Cylinder | `M3ColliderDesc.cylinder(radius, halfHeight)` |
| Cone | `M3ColliderDesc.cone(radius, halfHeight)` |
| Capsule | `M3ColliderDesc.capsule(radius, halfHeight)` |
| Trimesh (Heightfield) | `M3ColliderDesc.trimesh(vertices, indices)` |

Collider properties: `friction`, `restitution`, `density`, `localPosition`, `localRotation`, `isSensor`.

### Helper Methods (`M3PhysicsSystem`)

`M3PhysicsSystem` provides convenience methods that create the body and attach the collider in one call:

```dart
// 1. Scene constructor: inject the Rapier backend
class MyScene extends M3Scene {
  MyScene() : super(physics: M3PhysicsSystem(M3RapierPhysicsEngine()));
}

// 2. Static ground (fixed body)
physicsSystem.addBox(5, 5, 2, M3RigidBodyDesc.fixed()..position = Vector3(0, 0, -2));

// 3. Dynamic box linked to a visible entity
final entity = addMesh(cubeMesh, spawnPos);
entity.rigidBody = physicsSystem.addBox(
  0.5, 0.5, 0.5,
  M3RigidBodyDesc.dynamic()..position = spawnPos,
);

// 4. Other primitive helpers
physicsSystem.addSphere(radius, desc);
physicsSystem.addCylinder(radius, halfHeight, desc);
physicsSystem.addCapsule(radius, halfHeight, desc);
```

## 💃 Animation System

The engine supports complex character animations through vertex skinning and hierarchical transforms.

### Skinned Mesh
- **Skeleton Hierarchies**: Supports complex bone structures and parent-child dependencies.
- **Vertex Skinning**: Animations are processed directly in the vertex shader for maximum efficiency.
- **Joint Nodes**: Each joint is a `M3Node` in the transform hierarchy.

### Animation Blending
- **Cross-fading**: Seamlessly transition between different animation states (e.g., smoothly blending from "Idle" to "Run").
- **Bind Pose Cross-Fading**: Calling `crossFade` with an animation index < 0 smoothly transitions the character from the current animation clip back to the rest/bind pose using spherical linear interpolation (`_slerp`).
- **Multiple Clips**: Load and switch between multiple animation clips on a single mesh.

### BVH Support
- **BVH Parser**: Native parser for Biovision Hierarchy (.bvh) files, commonly used for motion capture.
- **BvhSkeleton**: High-level class to load, parse, and apply BVH animations to scene entities.
- **BvhAnimator**: Provides playback controls (looping, speed, seeking) for BVH data.

---
[[Geometry and Meshes]] | [[Input and Interactions]]
