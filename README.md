# Personal Blender skills

Personal skills for concept-driven modeling and turning detailed meshes into game assets and LODs:

- [`blender-image-to-game-asset`](skills/blender-image-to-game-asset/SKILL.md)
- [`concept-art-asset-assembly`](skills/concept-art-asset-assembly/SKILL.md)

Each skill includes its own references. The Zeusus examples describe specific
experiments, not universal requirements.

## Example: olive oil stall

This example shows a sprite reference and a Blender render of a reconstructed
market stall. It illustrates the [concept-art asset assembly](skills/concept-art-asset-assembly/SKILL.md)
workflow: preserve the recognizable layout while making editable 3D parts.

| Original *Zeus* sprite reference | Blender render of the stocked stall |
| --- | --- |
| ![Screenshot of the original olive oil stall sprite](examples/olive-oil-stall/original-reference.jpg) | ![Blender render of the reconstructed olive oil stall](examples/olive-oil-stall/blender-render.jpg) |

See the [example notes](examples/olive-oil-stall/README.md) for what the images
show and the reference image's provenance.

## Companion skills and tools

These workflows recommend the following companion skills **when available**:

| Personal skill | Companion skill | When to use it |
| --- | --- | --- |
| Both | `blender-core` | Operating Blender or `bpy`. |
| Both | `blender-asset-qa` | Checking a created or edited Blender asset. |
| `blender-image-to-game-asset` | `blender-retopology-uv`, `blender-texture-baking` | UV preparation or texture/bake work is requested. |
| `concept-art-asset-assembly` | `blender-image-to-game-asset` | Adapting an existing mesh, reconstructing dimension-driven parts, or building a gameplay LOD. |

The four external skills come from [EL4CTEO/blender-skills at
`1a1cc6c`](https://github.com/EL4CTEO/blender-skills/tree/1a1cc6c49312f9f370aae86f52b7b907f29c94f6/skills),
under its [MIT license](https://github.com/EL4CTEO/blender-skills/blob/1a1cc6c49312f9f370aae86f52b7b907f29c94f6/LICENSE).
They are maintained and installed separately: this repository contains only
the personal skills, and Codex does not automatically install or enforce the
companions listed here. If one is unavailable, perform the relevant checks with
available tools and report what was used.

The Forma CLI is required for [parametric hard-surface reconstruction](skills/blender-image-to-game-asset/references/forma-parametric.md).
Blender handles mesh editing, baking and final asset assembly. `orthodiff` is
optional for calibrated comparison, and a target renderer is needed when engine
validation is in scope.
See [dependency details](DEPENDENCIES.md) and the informational
[inventory](dependencies.json) for conditions and provenance. The Zeusus
checkout has project-scoped versions of the external skills; its `blender-core`
and `blender-asset-qa` contain local additions beyond the upstream revision.

### Install companion skills separately

For example, the following creates a **new** upstream checkout and links its
four companion directories into Codex. It preserves the upstream license and
does not replace an existing checkout or installed skill:

```sh
blender_dependency_checkout="$HOME/Development/GitHub/EL4CTEO-blender-skills"
blender_dependency_revision="1a1cc6c49312f9f370aae86f52b7b907f29c94f6"
if [ -e "$blender_dependency_checkout" ] || [ -L "$blender_dependency_checkout" ]; then
  printf 'Checkout exists; inspect it before proceeding: %s\n' "$blender_dependency_checkout" >&2
elif git clone https://github.com/EL4CTEO/blender-skills.git "$blender_dependency_checkout" &&
     git -C "$blender_dependency_checkout" checkout --detach "$blender_dependency_revision"; then
  mkdir -p "$HOME/.codex/skills"
  for skill in blender-core blender-asset-qa blender-retopology-uv blender-texture-baking; do
    source="$blender_dependency_checkout/skills/$skill"
    destination="$HOME/.codex/skills/$skill"
    if [ -e "$destination" ] || [ -L "$destination" ]; then
      printf 'Already exists; left unchanged: %s\n' "$destination" >&2
    elif [ ! -f "$source/SKILL.md" ]; then
      printf 'Skill not found; skipped: %s\n' "$source" >&2
    else
      ln -s "$source" "$destination"
    fi
  done
else
  printf 'Clone or checkout failed; inspect %s before retrying.\n' "$blender_dependency_checkout" >&2
fi
```

## Install personal skills

To make these skills discoverable by Codex, link each skill directory into
`~/.codex/skills`, using the path of your checkout. Existing entries are left
unchanged:

```sh
mkdir -p "$HOME/.codex/skills"
for skill in blender-image-to-game-asset concept-art-asset-assembly; do
  source="$HOME/Development/GitHub/blender-skills/skills/$skill"
  destination="$HOME/.codex/skills/$skill"
  if [ -e "$destination" ] || [ -L "$destination" ]; then
    printf 'Already exists; left unchanged: %s\n' "$destination" >&2
  elif [ ! -f "$source/SKILL.md" ]; then
    printf 'Skill not found; skipped: %s\n' "$source" >&2
  else
    ln -s "$source" "$destination"
  fi
done
```

The repository is distributed under the [Apache License 2.0](LICENSE).
