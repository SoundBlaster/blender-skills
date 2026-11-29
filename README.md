# Personal Blender skills

Personal skills for concept-driven asset creation and converting image-to-3D
meshes into game assets:

- [`blender-image-to-game-asset`](skills/blender-image-to-game-asset/SKILL.md)
- [`concept-art-asset-assembly`](skills/concept-art-asset-assembly/SKILL.md)

Each skill includes its own references. The Zeusus examples describe specific
experiments, not universal requirements. The skills may use other Blender or
asset QA skills when those are available; those third-party skills are not
included in this repository. See [skill dependencies](DEPENDENCIES.md) and the
machine-readable [inventory](dependencies.json) for sources and conditions.

To make these skills discoverable by Codex, link each skill directory into
`~/.codex/skills`, using the path of your checkout. `ln -s` will fail if an
entry with that name already exists; inspect existing entries before replacing
them.

```sh
ln -s "$HOME/Development/GitHub/blender-skills/skills/blender-image-to-game-asset" \
  "$HOME/.codex/skills/blender-image-to-game-asset"
ln -s "$HOME/Development/GitHub/blender-skills/skills/concept-art-asset-assembly" \
  "$HOME/.codex/skills/concept-art-asset-assembly"
```

The repository is distributed under the [Apache License 2.0](LICENSE).
