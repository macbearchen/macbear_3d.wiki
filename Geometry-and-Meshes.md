# Geometry and Meshes

Macbear 3D provides a powerful suite for procedural geometry generation and 3D model loading.

## 📦 Procedural Primitives

The engine includes optimized builders for common 3D shapes:
- **Cube / Box**: Standard box with normal and UV support.
- **Sphere**: UV-Sphere with configurable subdivisions.
- **Torus**: Configurable ring geometry.
- **Cylinder & Capsule**: Essential for character controllers and mechanical parts.
- **Plane**: Standard quad with tiling support.
- **Terrain & Tiled Terrain**: Real-time terrain generation via `M3TerrainGeom`, `M3HeightField.fromHeightmap`, `M3TerrainTileGeom`, and `M3TiledTerrain`. Supports chunked/tiled terrain rendering with dynamic Level-of-Detail (LOD) levels (32x32 -> 16x16 -> 8x8 -> 4x4) and boundary seam stitching to prevent T-junction gaps between adjacent tiles. Supports standard 8-bit RGBA heightmaps as well as high-precision 16-bit grayscale PNG heightmaps. **`M3HeightField.heightAt(x, y)`** provides bilinear-interpolated world-space height at any XY coordinate (returns `0` outside terrain bounds).
- **Tiled Plane Mesh (`M3TiledPlaneMesh`)**: A tiled plane mesh with per-tile material builder and optional per-vertex height callback (`onVertex`). Includes `fromTotalSize` constructor and `getTileSubMesh` / `tyIndex` helpers; geometry is shared when no `onVertex` is provided.
- **Line Geometry (`M3LineGeom`)**: Custom 3D line primitives for paths, debug lines, and wireframes.

Each primitive generates:
- **Vertices, Normals, UVs, and Tangents**: Primitives auto-calculate tangent vectors for tangent-space normal mapping.

## ✍️ Native 3D Text System

Native 3D text generation with high control:
- **TTF Parser**: Reads binary `.ttf` files directly in Dart.
- **Ear-clipping Triangulation**: Robust algorithm for converting glyph outlines into triangles.
- **Styling**: Supports extrusion depth and beveling for a premium look.

## 🤖 glTF 2.0 & OBJ Support

For complex assets, the engine supports standard formats:
- **glTF 2.0 (.gltf, .glb)**: Preserves hierarchy, materials (PBR metallic-roughness, ORM packed occlusion-roughness-metallic texture, sRGB diffuse/baseColor textures with hardware linear conversion, normal maps with per-texture scale, alpha mode & cutoff, double-sided flag), vertex skinning/joints, and imports vertex tangents (or computes fallback tangents). Supports chunked HTTP streaming model download with real-time progress callbacks (`M3DownloadProgressCallback`).
- **OBJ**: Lightweight support for legacy assets with basic material mapping.

## 📐 Mesh & Geometry Classes
- `M3Geom`: The raw vertex/index data buffer (VBO/EBO) with position, normal, UV, tangent, skinning weights, and color attributes. Manages Vertex Array Objects (VAO) via `_setupVAO`, `_bindVertexAttributes`, and `_unbindVertexAttributes`. Index count is tracked via `indexCount`.
- `M3Mesh`: Links a `M3Geom` with one or more `M3Material` (sub-meshes).
- `M3InstancedMesh`: Entity subclass for GPU hardware instanced rendering. Manages per-instance transform matrices (3x4 affine layout) and per-instance colors (`setColorAt`, `getColorAt`, `colorsData`).
- `M3InstanceBuffer`: Dynamic streaming instance buffer providing packed instance data for instanced draw calls.
- `M3Entity`: A scene instance with transform (pos/rot/scale) and mesh reference.
- `M3Node`: Base class for hierarchical transform nodes (Entities, Cameras, Lights, Joints).

---
[[Rendering Pipeline]] | [[Physics and Animation]]
