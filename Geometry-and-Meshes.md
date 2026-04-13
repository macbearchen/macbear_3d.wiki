# Geometry and Meshes

Macbear 3D provides a powerful suite for procedural geometry generation and 3D model loading.

## 📦 Procedural Primitives

The engine includes optimized builders for common 3D shapes:
- **Cube**: Standard box with normal and UV support.
- **Sphere**: UV-Sphere with configurable subdivisions.
- **Torus**: Configurable ring geometry.
- **Cylinder & Capsule**: Essential for character controllers and mechanical parts.
- **Plane**: Standard quad with tiling support.
- **Pyramid**: Simple triangular base pyramid.

Each primitive generates:
- **Vertices**: (x, y, z) coordinates.
- **Normals**: For correct lighting calculations.
- **UVs**: For texture mapping.
- **Tangents**: For normal mapping support.

## ✍️ Native 3D Text System

One of Macbear 3D's standout features is its native 3D text generation:
- **TTF Parser**: A custom-built parser that reads binary `.ttf` files directly in Dart, extracting glyph contours and paths.
- **Ear-clipping Triangulation**: Robust algorithm for converting glyph outlines into triangles, featuring:
  - **Hole Support**: Correctly renders characters like 'O' or 'B'.
  - **Extrusion**: Adds depth to 2D glyphs.
  - **Beveling**: Smooths the edges of the 3D text for a premium look.

## 🤖 glTF 2.0 Integration

For complex assets, Macbear 3D supports the industry-standard **glTF 2.0** format (both `.gltf` and `.glb`):
- **Scene Hierarchy**: Preserves the parent-child node structure.
- **Material Support**: Automatically maps glTF materials to `M3Material` (PBR).
- **Skins & Joints**: Full support for vertex skinning and joint hierarchies.
- **Binary Buffers**: High-performance loading of vertex/index data.

## 📐 Mesh & Geometry Classes
- `M3Geom`: The raw vertex/index data buffer.
- `M3Mesh`: Links a `M3Geom` with a `M3Material`.
- `M3Entity`: The instance in the scene that has a position, rotation, and links to a `M3Mesh`.

---
[[Rendering Pipeline]] | [[Physics and Animation]]
