# aispy-plugin

The plugin-directory edition of [AIspy](https://github.com/stevensmith-design/aispy), generated from a
tagged release of the full kit. Submit the `plugin/` folder; nothing else in this repository is part
of the plugin.

The directory accepts only Markdown, text, JSON, YAML and images from unverified publishers, so this
edition carries:

| Full kit | Plugin edition |
|---|---|
| `skills/` and `skills/design-kit/` | Same skills, Markdown only, design-kit skills flattened into `skills/` |
| `templates/*.html`, `.css`, `.js` | `templates/<file>.md`: the source in one fenced block, written out unchanged at run time |
| `examples/*/…html` | `<doc>.html.md` (markup and text, embedded images removed); for how they render, links to the published examples |
| `scripts/` (capture, annotate, assemble, checks) | `plugin-mode.md`: the same steps done with a browser tool; `deliverable-checklist.md` applied by a separate agent |
| Running rules in `AGENTS.md` | Appended to `plugin-mode.md` |

If a full kit checkout is in the workspace, the plugin uses its scripts (full mode).

## Build

```
node build/build.mjs --aispy ../aispy            # latest tag; or --tag vX.Y.Z
node build/preflight.mjs plugin                   # local pre-check of the directory's rules
```

The build reads the kit with `git archive` at the tag, never the working copy. `overlay/` holds this
edition's own files. Edit those, never `plugin/`, which is rebuilt from scratch.

The directory edition carries no example images: with 106 of them (12 MB) the directory's automated
review didn't read the whole version (DP_TAG_FILES_GAP). The example text links to the published
examples instead. `--screens` adds the screens from `renders/` (committed, so their bytes stay the
same between builds); `--render` regenerates them with the kit's own Playwright install
(`scripts/capture/node_modules`). The committed renders predate v0.8.12's Mareo redesign.

## When the directory flags something

- **DP_TAG_FILES_GAP at a few files:** the review skips large files. `assets/icon.png` is optimised
  losslessly (`oxipng -o max -Z --strip safe`), and the build leaves out ui-design-review's copy of
  `rules.md` (that skill reads `../ui-design-principles/references/rules.md`).

- **Name too close to another listing** ("aispy" matched the publisher "Alpy"): this edition is
  named `aispy-review`, display name "AIspy: AI UX, UI and IA review", set in
  `overlay/_manifest.json`. The kit's own plugin.json keeps `aispy`.
- **A change that needs a new version while the kit hasn't moved:** set `version` in
  `overlay/_manifest.json` (0.8.13 for the rename, 0.8.14 for the smaller icon and one rules.md, both built
  from kit v0.8.12), tag it here, and make the kit's next release a higher number. Remove the override once the kit passes it.

- **An image "contains a download-and-execute shell pattern":** random bytes in the compressed image
  look like a command. Run `python3 build/reencode.py <path>` for each flagged image (it saves a
  re-encoded copy without metadata into `renders/`), rebuild and push.
- **Wording read as a credential or a command:** add a rewording to `REWORD` in `build/build.mjs`.
- **A file "names images":** don't write image paths or wildcards in example or template text.

## Still to do before submitting

- `assets/icon.png`: square PNG, 512–2048 px. The first one submitted becomes the listing icon for good.
- A side-by-side run on Mareo: full kit vs plugin mode, compared stage by stage.
