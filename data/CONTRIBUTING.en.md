# How to contribute

[中文](CONTRIBUTING.md)

This filter is improved as people use it. If something is hidden that shouldn't be, a valuable drop doesn't stand out, a skin is hard to read or a translation sounds off, please tell us.

## 1. Feedback and votes

- **On GitHub**: open an Issue at https://github.com/heiwuseng/poe2-filter
- **Chinese players**: comment or send a direct message to **叛逃的黑武僧** on Douyin or Xiaohongshu. Votes on things like the default skin or the default drop sounds are held there, and the results ship through the tool's auto-update

Three things help us fix it fastest:

1. Which stage (Campaign, Early Maps … Endgame Speed Farm) and which skin you use
2. What item and where: an in-game screenshot is best
3. What you think it should do: show or hide, which tier

## 2. Pull requests

### Rules

The rule library in `library/` is generated from our rule source. If you edit the file, we port the change into the source by hand and publish a new revision. More useful than an edited file is an Issue or PR that says:

- Which rule (each has an `id`, e.g. `hws.hide8`) or which item (English base name)
- What to change and why (what happened in game)

### Skins

- One file per skin in `skins/`, following the existing ones: `id` in lowercase letters, digits and `-`; `name` is the skin's display name
- All 45 roles (`A0` … `UNMATCHED`) and the waystone section must be present; colours are 0–255, font sizes 18–45
- A new skin gets a new `id` and the file name `<id>-r1.json`. For changes to an existing skin, say which skin and which roles in the PR
- We run the same checks the tool runs; only passing skins are accepted

### Translations

- One file per language in `i18n/`. In `dict`, the left side is the Simplified Chinese source and the right side is the translation: only change the right side
- Keep placeholders like `{0}` and `{n}` exactly, with the same count as the Chinese
- Keep button and label text short; text that doesn't fit the interface fails the checks
- For item names and game terms, use the game client's official text in that language

### For every contribution

- Don't edit `manifest.json` or published revisions; we bump revisions when we publish
- Only submit your own work. Don't include other people's filters, sounds or images without their permission
- Contributions are published under this folder's license ([LICENSE.md](LICENSE.md)), and you agree that 叛逃的黑武僧 may use them in the "POE2 Filter Regex" tool and its future versions

## 3. What happens next

We read feedback regularly and pick what to change; changes reach everyone through auto-update. Not every suggestion will be taken, and we decide what changes and how. Accepted ones are credited in the update notes.
