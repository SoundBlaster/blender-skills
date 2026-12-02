---
name: concept-art-asset-assembly
description: Decompose a visual reference into reusable and new 3D parts, inventory existing assets, and assemble an editable game asset or scene matched to the reference. Use for concept-driven modular modeling or kitbashing; not for mere image description or AI-mesh retopology alone.
---

# Concept-art asset assembly

Produce the requested visual asset, preserving the reference's distinctive structure, not just its subject or colors. Choose a level of finish and a modeling method suited to the user's request; a simple-looking image can still depend on exact arrangement, roof geometry, characteristic contours, occlusion and proportions.

## Plan from the image

- Inspect the supplied image and any existing in-game scene. Identify the intended camera, lot footprint, dominant silhouette, major masses, roof planes, openings, supports and their spatial relationships. Separate structural features from decorative texture and tiny objects. Mark hidden sides, dimensions and perspective distortions as **inferences**, not facts. A single image does not establish a consistent orthographic plan.
- Write a concise component plan when helpful: visual role and relative position, geometry or existing part, likely reuse source, and uncertain items. Prioritize proportions and readable negative spaces before surface finish. Preserve user-specified sloping, asymmetry, curves and structural relationships; do not replace them with generic cubes.
- When generating a new reference from an existing image, validate a structure pass with the base, major volumes, and openings visible. Add movable props and ornament in a detail pass. If an image-to-3D fit shows a bent edge or another disputed feature, locate the earliest stage where it appears. Mark areas of uncertain shape or occlusion before transferring geometry. Treat a generated plan as another hypothesis and verify it against the source evidence.
- Search the actual project libraries, kits, scenes and runtime assets first. Inspect candidate geometry, scale, material, orientation, license/provenance and placement semantics before reuse. Distinguish a named asset or generator from a verified visible match. Reuse as linked instances where appropriate and leave source files untouched. Keep scene terrain, ground or vegetation independent if the engine already owns them, unless the requested asset needs a self-contained preview.
- Decide for each part: reuse as-is, adapt a copy, intentionally model a new component, or defer. A generation service or image-to-3D is an option when appropriate and authorized, not a dependency for simple editable geometry. Do not claim an AI-generated 3D source, manual modeling, physical accuracy, or exact fidelity unless actually evidenced.

## Build and review

- Assemble an editable candidate from large masses to secondary details. Use Blender UI or scripting as available and appropriate; honestly describe the method. Group and name parts so humans can revise the layout. Match the target footprint, scale, orientation and ground level without disturbing existing project work.
- At each meaningful stage compare the candidate with the reference from a similar camera. Inspect an opposite angle or orthographic top/side and wireframe when the asset must work with a free camera. A good isometric screenshot alone does not validate hidden sides, true geometry or engine behavior. Identify mismatches and fix visible issues before calling the result finished; artistic acceptance belongs to the user.
- Add an oblique view or isolate the relevant parts when an orthographic elevation overlaps supports, openings, or other features you need to check individually. For a rendered concept, compare hue, pattern scale, and texture direction in named surface regions. Note lighting or exposure differences before interpreting a color measurement.
- When creating/editing Blender assets, use available `blender-core` and `blender-asset-qa` guidance. Check geometry and materials including coplanar overlaps, intersection artifacts, normals, scale, missing texture/UVs and detached parts. Keep evidence of failed gates and report meaningful limitations; a blockout is not a production-ready asset. Do not present a test render as an engine result.
- Finish only to the requested stage. If engine integration is in scope, export a separate copy, reimport it, verify orientation, materials, footprint, collision and actual renderer behavior; follow project build and testing instructions. Preserve the editable source. Use `blender-image-to-game-asset` for image-to-3D adaptation, dimension-driven reconstruction with Forma, or a cheaper gameplay version of an authored asset.

For a concrete example of a decomposition and decisions, see [references/granary-example.md](references/granary-example.md).
