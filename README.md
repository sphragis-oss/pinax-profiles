# pinax-profiles

Community profiles for [pinax](https://github.com/sphragis-oss/pinax), the domain-agnostic dashboard framework for Obsidian. Each file under `profiles/` is a self-contained bundle: import it and you have a working dashboard.

## Install a profile

Two ways, both in Settings → Pinax → Share profiles:

1. **Import from URL**: enable "Web embeds" for your active profile, then paste the raw URL of a bundle, e.g. `https://raw.githubusercontent.com/sphragis-oss/pinax-profiles/main/profiles/journal.pinax-profile.json`
2. **Paste**: open the bundle file, copy its JSON into the "Import bundle" box.

Imported profiles always start with **zero trust**: web embeds, command buttons, note writing, and custom widget code stay off until you enable them for that profile. Bundled `widgets.js` code never runs before you turn on "Custom widget code".

## Profiles

| Bundle | What it is | Needs |
|---|---|---|
| `journal.pinax-profile.json` | Daily journal: today's note, quick log form, consistency heatmap, entry stats | notes under `journal/` named `YYYY-MM-DD.md` |
| `tasks.pinax-profile.json` | Mini kanban: status board, new-task form, open count | notes under `tasks/` with `status` frontmatter |

## Contribute

PRs welcome. A bundle is `{"pinaxBundle": 1, "id": "<lowercase-id>", "profile": {...}}`, where `profile` validates against [profile.schema.json](https://github.com/sphragis-oss/pinax/blob/main/profile.schema.json). Include a `widgets.js` string field only if the profile truly needs custom code, and say so in the table above. See [AUTHORING.md](https://github.com/sphragis-oss/pinax/blob/main/AUTHORING.md) for the widget reference.
