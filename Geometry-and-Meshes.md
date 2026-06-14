# Geometry and Meshes

Macbear 3D provides a powerful suite for procedural geometry generation and 3D model loading.

## 📦 Procedural Primitives

The engine includes optimized builders for common 3D shapes:
- **Cube / Box**: Standard box with normal and UV support.
- **Sphere**: UV-Sphere with configurable subdivisions.
- **Torus**: Configurable ring geometry.
- **Cylinder & Capsule**: Essential for character controllers and mechanical parts.
- **Plane**: Standard quad with tiling support.
- **Terrain**: Noise-based heightfields or image-based heightmaps for landscapes via `M3TerrainGeom`. Supports standard 8-bit RGBA heightmaps (`fromHeightmapImage` and `fromHeightmapAsset`) as well as high-precision 16-bit grayscale PNG heightmaps (with custom IHDR chunk parsing) using bilinear interpolation for smooth, pixel-perfect elevations.

Each primitive generates:
- **Vertices, Normals, UVs, and Tangents**.

## ✍️ Native 3D Text System

Native 3D text generation with high control:
- **TTF Parser**: Reads binary `.ttf` files directly in Dart.
- **Ear-clipping Triangulation**: Robust algorithm for converting glyph outlines into triangles.
- **Styling**: Supports extrusion depth and beveling for a premium look.

## 🤖 glTF 2.0 & OBJ Support

For complex assets, the engine supports standard formats:
- **glTF 2.0 (.gltf, .glb)**: Preserves hierarchy, materials (PBR), and skins/joints.
- **OBJ**: Lightweight support for legacy assets with basic material mapping.

## 📐 Mesh & Geometry Classes
- `M3Geom`: The raw vertex/index data buffer (VBO/EBO).
- `M3Mesh`: Links a `M3Geom` with one or more `M3Material` (sub-meshes).
- `M3Entity`: A scene instance with transform (pos/rot/scale) and mesh reference.
- `M3Node`: Base class for hierarchical transform nodes (Entities, Cameras, Lights, Joints).

---
[[Rendering Pipeline]] | [[Physics and Animation]]
