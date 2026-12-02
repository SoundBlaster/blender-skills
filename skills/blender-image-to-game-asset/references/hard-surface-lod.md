# Hard-surface LOD and baking

Use this workflow for a lower-cost gameplay mesh of an approved building or prop. Keep the detailed asset available for baking and for a close view when the target budget supports it.

## Budget by part

- Identify the detail that must read at the intended screen size. Capture a game frame when possible and record the viewport, projected size of the asset, camera angles, and nearest view expected for this LOD. Keep a second capture at a grazing or reverse angle if those views are reachable.
- Count exported triangles by part, including caps and independent elements. A few jars, rope turns, chamfered boards, or hidden interior rings can cost more than the main silhouette. Give each component a provisional budget based on how much of its shape reads on screen. Include the total material slots and texture sizes in the comparison.
- Write down the visible or functional features that must survive. Examples include the number of stair treads, a hollow rim, a usable opening, a continuous groove, or an outlet aligned with a receiver. Check observable geometry independently of the render wherever a count, ray, bounds check, or measurement can establish it.

## Choose the smallest useful geometry

| Feature | Starting point for a gameplay LOD |
| --- | --- |
| Flat base, masonry face, timber or board | One quad per visible plane. Join adjoining masses where internal faces are hidden. Move individual blocks, joints, nail heads and small bevels into maps. Retain a bevel where it changes the outline or highlight enough to read. |
| Stairs and stepped walls | Use a continuous stepped profile with a plane for each tread and riser. Preserve the count, pitch and silhouette. Project joints that cross from the top to the side from the same source. |
| Cylinder, post end or vessel | Try 8 or 12 sides as a starting point and adjust for projected diameter. Each band between profile rings costs two triangles per side. A simple flat cap adds two fewer triangles than the number of sides. Keep only profile rings that carry the outline, rim, lip or visible cavity. |
| Rope, wire or narrow strap | Put tight wraps on the supporting surface or a simple sleeve. A few connected square-section spans can carry sag or a silhouette. Try a textured card for a thinner detail where viewing angles, alpha, and shadows support it. |

Remove an underside or other hidden surface after checking allowed camera angles, movement and reuse. Keep shared placement, orientation and pivot across levels. Where visual LODs can vary independently, use stable selection and collision.

For geometry that needs repeatable dimensional edits, use [parametric reconstruction with Forma](forma-parametric.md) before the Blender bake. Keep the approved bake source and the procedural geometry source separately.

## Transfer and verify the surface

1. Prepare uniquely laid-out UVs with padding for projected areas. Split UVs at hard edges and triangulate the low mesh before a tangent-space normal bake. Reuse trim UVs for surfaces outside the projection where appropriate.
2. Bake high-to-low base color and tangent-space normals. Group the bake by part or use a cage where adjacent surfaces interfere. Inspect missed rays and bleed around recesses. Treat photo or concept brightness as color evidence. Derive stone relief from authored geometry or an explicit height field so pigment variations need not become dents. Keep broad illumination separate from base color.
3. Check seams and corners in the maps and on the model. Inspect joints that continue across two faces, openings, and parts with a dark background that might hide projection misses. Use a grazing light to inspect the normal response. Keep normal maps in data color space. Where the same material can serve baked and trimmed regions, consider a shared atlas to keep the triangle savings from adding material slots or unnecessary texture cost.
4. Compare locked renders of the two meshes at the intended game pixel scale, then at close range and from an opposite or grazing angle. Include wireframe for geometry review. Record dimensions, per-part triangles, slots and maps after export and reimport. If runtime switching is included, check the transition in the target renderer, preferably by projected size or orthographic zoom with hysteresis where needed. Record renderer performance separately from authoring and export evidence.

## Measured example

An authored stone press went from **15,388** to **2,094** triangles. The rebuilt platform, four-step staircase, and workbench together used **146** triangles. The detailed version supplied the projected color and normals. The simplified version used two 1024 × 512 maps and kept the three material slots. The authoring checks used matched Blender views, geometric checks of the treads and drainage, and a checked USDZ reimport. Use these counts as observations from one asset.

In a later iPhone Air review, LOD1 was selected at launch for the entire session. The owner judged the visual difference negligible at the gameplay zoom shown. The in-game captures use slightly different camera angles, so this evidence supports a qualitative comparison. Automatic transitions and device performance remain unmeasured.
