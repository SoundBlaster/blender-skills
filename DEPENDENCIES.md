# Skill dependencies

The personal skills are instructions, not executable packages. The companion
skills below are **recommended when available**, with two relevant only to a
specific stage. Their presence is not automatically enforced. If a companion
is unavailable, inspect the task and apply the relevant modeling or QA checks
using the tools available; do not claim that the missing skill was used.

| Personal skill | Companion | When |
| --- | --- | --- |
| Both | `blender-core` | Operating Blender or `bpy`. |
| Both | `blender-asset-qa` | Creating or editing a Blender asset and checking its geometry and materials. |
| `blender-image-to-game-asset` | `blender-retopology-uv`, `blender-texture-baking` | UV preparation or texture/bake work is in scope. |
| `concept-art-asset-assembly` | `blender-image-to-game-asset` | Adapting an existing mesh or building a gameplay LOD. This companion is in this repository. |

The four external companions come from [EL4CTEO/blender-skills at
`1a1cc6c`](https://github.com/EL4CTEO/blender-skills/tree/1a1cc6c49312f9f370aae86f52b7b907f29c94f6/skills),
under its [MIT license](https://github.com/EL4CTEO/blender-skills/blob/1a1cc6c49312f9f370aae86f52b7b907f29c94f6/LICENSE).
Their exact paths and revision are recorded in
[`dependencies.json`](dependencies.json). That file is an informational
inventory, not a Codex dependency declaration or an automatic installer.
Install external skills separately using the skill installation method for
your environment; do not copy them into this repository as personal work.

Blender itself is needed when the task calls for Blender. The concept-art
workflow can use another authoring tool when appropriate. `orthodiff` is an
optional comparison tool when available; a target renderer is needed for
engine validation when that stage is requested. A reference to a companion
skill does not install the tool it describes.

The Zeusus checkout contains locally modified versions of `blender-core` and
`blender-asset-qa`. The pinned upstream files are their provenance baseline,
not identical replacements for those project-specific additions. Zeusus also
contains the two conditional companion skills. This location is project-scoped
and does not establish that they are installed globally.
