# Geometric comparison and house pilot

## Orthodiff, when present

The Zeusus checkout contains `blender-demo/orthodiff`. Read its `README.md` for current installation, exact commands and limitations; do not assume it is installed globally. Its render supports GLB/GLTF/BLEND, camera-frame controls, diagnostic surface normals and experimental internal lines. It compares already-registered views and produces an HTML report.

Example, after arranging both meshes in matching world coordinates and choosing a common frame large enough for both:

```sh
orthodiff render source.glb --views front right top --features \
  --ortho-scale 1.2 --center 0 0 0 --output out/source
orthodiff render candidate.glb --views front right top --features \
  --ortho-scale 1.2 --center 0 0 0 --output out/candidate
orthodiff compare out/source/front.png out/candidate/front.png \
  --reference-edges out/source/front_edges.png --candidate-edges out/candidate/front_edges.png \
  --reference-normals out/source/front_normal.png --candidate-normals out/candidate/front_normal.png \
  --output out/report-front
```

The span and center above are examples, not suitable defaults. Supply a Blender path when needed. Repeat for the other views. Use actual compatible camera metadata and verify it; tool metadata does not prove that meshes themselves are aligned. Diagnostic edge extraction responds to face normals and depth, not semantic architecture. Independently normalized depth passes do not currently provide physical depth error. A single isometric game sprite isn't a calibrated orthographic drawing; don't silently register it and report physical accuracy. Compare such a sprite visually, and use a calibrated multi-view set when it exists.

## Observed pilot, not a recommended recipe

The house pilot is under `references/concept_models/orthodiff_house_pilot_20261125` in the Zeusus checkout, if available. It started with an approximately 70,030-triangle single-mesh GLB. Collapse Decimate retained UV layers but visibly broke surfaces at 3,000 triangles and stalled around 1,559 triangles for more aggressive targets. Voxel remesh plus Decimate made lower-count geometry, but lost usable UV correspondence and smoothed fine forms. The user identified the intended alternative: reconstruct simple roof, walls, floor and fence, reserving small details for later texture work. A 172-triangle scripted blockout became a 236-triangle curved-wall draft after adding silhouette edges. The user described it as a creative allusion rather than an accurate copy. The latter draft's QA reports missing UVs and z-fighting, and baking and engine validation were not performed.

The pilot demonstrates why triangle count and silhouette alone are inadequate. It does not demonstrate a successful high-to-low texture bake or establish an appropriate universal triangle budget. Use its comparison images and QA JSON as evidence of this one experiment, not as acceptance thresholds for a different asset.
