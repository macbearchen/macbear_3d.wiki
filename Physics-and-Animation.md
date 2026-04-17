# Physics and Animation

Macbear 3D integrates a high-performance physics engine and a robust skeletal animation system.

## ⚙️ Physics Engine (`M3OimoPhysics`)

Powered by **OimoPhysics**, the physics engine provides real-time rigid body simulation:
- **Asynchronous Simulation**: Physics updates on a fixed time step (`1/60s` by default), independent of the rendering frame rate.
- **State Interpolation**: Smooths the motion between physics steps to prevent "jitter" at high or variable refresh rates.
- **Rigid Body Primitives**: Supported shapes include Box, Sphere, Cylinder, and Capsule.
- **Dynamic & Static Objects**: Easily define static ground/walls and dynamic entities that react to gravity and collisions.

### Key Usage:
```dart
// Adding a dynamic box to the world
final rb = M3AppEngine.instance.physicsEngine.addBox(1.0, 1.0, 1.0, position: Vector3(0, 5, 0));
entity.rigidBody = rb; // Link entity to physics body
```

## 💃 Animation System

The engine supports complex character animations through vertex skinning and hierarchical transforms.

### Skinned Mesh
- **Skeleton Hierarchies**: Supports complex bone structures and parent-child dependencies.
- **Vertex Skinning**: Animations are processed directly in the vertex shader for maximum efficiency.
- **Joint Nodes**: Each joint is a `M3Node` in the transform hierarchy.

### Animation Blending
- **Cross-fading**: Seamlessly transition between different animation states (e.g., smoothly blending from an "Idle" animation to "Run").
- **Multiple Clips**: Load and switch between multiple animation clips on a single mesh.

### BVH Support
- **BVH Parser**: Includes a specialized parser for the Biovision Hierarchy (.bvh) format.
- **BVH Animator**: Link BVH animation data to any bone hierarchy for realistic human-like motion.

---
[[Geometry and Meshes]] | [[Input and Interactions]]
