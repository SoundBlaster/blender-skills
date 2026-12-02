# Parametric hard-surface reconstruction with Forma

Choose this workflow when a requested edit can be expressed as a dimension, profile, or relationship. Typical parts include supports, plinths, stair profiles, openings, rails, and vessels of revolution. Forma-Pipe provides a CAD-style approach to these parts. A model can derive the placement of two supports from their width and desired clear gap, so the gap survives changes to the width. Use Blender mesh tools for surfaces whose shape depends on irregular contours, artistic deformation, or existing edge flow.

## Required tool

Use the `forma` CLI. Run `forma version` to identify the binary before relying on it. The tested version and source revision are in the [dependency inventory](../../../dependencies.json). To reproduce the tested build, use a fresh directory or reuse a checkout at the pinned revision:

```sh
git clone https://github.com/wrong-nebula/forma.git forma-src
git -C forma-src checkout --detach cd97701f0ec5589fc2e38bb479f9857ef367ccfc
cargo build --locked --release --manifest-path forma-src/Cargo.toml -p forma-cli
FORMA_BIN="$PWD/forma-src/target/release/forma"
"$FORMA_BIN" version
```

Honor the project's cache and installation settings. Use an existing compatible binary when available. If the binary is unavailable, report the missing dependency for this workflow. MCP is optional.

## Model a revisable part

1. Choose units, up axis, origin, footprint, and the visible or functional features that must survive. Record which dimensions come from an approved model and which came from an approximate reference. A Tripo reconstruction can guide proportions and reveal uncertain areas.
2. Name the dimensions the user may change and express dependent dimensions and locations from them. Prefer analytic primitives, extruded profiles, sweeps, or boolean cuts for solids. Keep separately editable named parts and keep the `.forma` source with the geometry export.
3. For closed solids, evaluate with `--strict`. Check bounds and section profiles as well as manifoldness. Use `clearance` for a declared gap, then vary a key parameter and confirm the expected geometry changes. Review the openings and silhouette from matched views.

Save this example as `support-pair.forma`. The known gap is `0.68` and each support has a section of `0.12 × 0.14`. A change to `post_width` moves both centers symmetrically while preserving the gap.

```forma
post_width = 0.12
post_height = 0.9
clear_gap = 0.68
offset = (clear_gap + post_width) / 2
left_post = box(post_width, 0.14, post_height, at=(-offset,0,0), z0=0)
right_post = box(post_width, 0.14, post_height, at=(offset,0,0), z0=0)
clearance(left_post, right_post)
section(left_post, post_height / 2)
```

```sh
"${FORMA_BIN:-forma}" eval --strict --json --scene --out support-pair.glb --render support-pair.png support-pair.forma
```

## Hand off to Blender

Use `--scene` for a multi-part GLB. The pinned CLI's scene export writes Z-up coordinates. The standard Blender GLB importer interprets these as Y-up. For this path, rotate the imported group by −90° around the world X axis at the scene origin. Verify named parts, world-space bounds, origin, and triangle count after import. In Blender, prepare bake UVs, project color and normal maps, and validate the target export. Forma's default GLB UVs use box projection, so check island overlap and padding before using them for a bake.

## What the press pilot showed

A dimension-driven press rebuilt in Forma had **1,468 triangles** versus **2,094** in the approved gameplay LOD. Its four tread heights matched. Its isometric silhouette IoU was **98.9%** above the ground strip. The reconstruction took dimensions from the approved model and used an image-to-3D mesh as a visual reference. The comparison used neutral shading and geometry checks.

The direct importer rejected the two raw Tripo meshes at the **32 MiB** and **200,000-face** limits respectively. Starting from a Blender-prepared 50,000-face mesh, Forma decimation stopped at **10,426** faces when targeting 2,094. Voxel remesh plus decimation reached **2,094** but distorted thin features and left **149** non-manifold edges. Use this workflow to reconstruct controlled geometry. Evaluate automatic simplification independently when retaining an existing mesh's details is the goal.
