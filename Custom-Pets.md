# Custom Pets

Islet's pet reacts to your PC: it codes while an agent works, dances to music, gets sick on low battery and plants a flower after a focus session. You can swap it for any pet in the **Codex Pets** format.

## Load a pet

Settings → **Choose a pet…**, then pick a `.zip` or its `pet.json`. Islet checks it and copies it to `%APPDATA%\islet\pets\<id>\`. **Use the cat** switches back to the built-in pet.

Only use pets you made or that are licensed for you to use. Don't share packs of other people's characters or of real people.

## The format

A pack is a folder (or a zip of one) with two files, `pet.json` and a sprite sheet:

```json
{ "id": "doudou", "displayName": "Doudou", "spritesheetPath": "sheet.webp" }
```

- `id` becomes the folder name (lower-case letters, digits and `-`).
- `spritesheetPath` is a `.webp` or `.png` next to `pet.json`, at most 20 MB.

The sheet is a grid of **192 × 208 px** frames, **8 columns**, one row per animation:

| Version | Rows | Sheet size |
|---|---|---|
| v1 | 9 | 1536 × 1872 |
| v2 | 11 | 1536 × 2288 |

## Which row each mood plays

Frames play left to right at 8 fps (sleepy moods at 2 fps), using the first frames of the row.

| Row | Name | Frames used | Moods |
|---|---|---|---|
| 0 | idle | 6 | idle, sleep, sleepy, zen |
| 3 | waving | 4 | alert, plant, hello |
| 4 | jumping | 5 | dance, love, happy, charge |
| 5 | failed | 8 | sick, cold |
| 6 | waiting | 6 | ask, hot |
| 7 | running | 6 | code, rush |
| 8 | review | 6 | work |

Islet doesn't use rows 1 and 2 yet, but they must exist so the sheet has the right size.

## Errors

| Message | Meaning |
|---|---|
| This isn't a pet: pet.json is missing or unreadable. | The folder has no `pet.json`, or it isn't valid JSON. |
| No pet.json inside that zip. | The zip doesn't contain a `pet.json`. |
| The pet's sprite sheet must be a .webp or .png file. | `spritesheetPath` points at another file type. |
| The sprite sheet … is missing next to pet.json. | The image isn't in the same folder as `pet.json`. |
| The sprite sheet is too large (over 20 MB). | Shrink or recompress the sheet. |
| The sprite sheet should be 1536x… for a v… pet. | The sheet doesn't match the sizes above. |
| That zip is too big to be a pet. | The zip unpacks to over 64 MB or has too many files. |
