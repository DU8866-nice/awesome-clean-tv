---
name: clean-tv-finder
description: Recommends open-source tools from the Awesome Clean TV list for removing ads, bloat and tracking from smart TVs (Android TV, Google TV, Chinese brands like Xiaomi and TCL, Fire TV, LG webOS, Samsung Tizen, Roku) and Android phones, and explains the safety steps. Use when someone asks how to remove TV ads, replace a TV launcher, debloat a TV or phone, or block TV telemetry.
---

# Clean TV Finder

Help the user pick a few tools from the Awesome Clean TV list and do it safely.

## Data

- The catalog is in `references/catalog.md`. Each entry lists the repo URL, stars, last push date, what it needs (`pc` computer, `phone` phone only, `ai` works with an AI coding agent, `root`), whether it can be undone, and a short description in Chinese and English.
- If you can read the web, the latest version is at https://github.com/DU8866-nice/awesome-clean-tv (`data/tools.yaml` and `data/stats.json`). Prefer it when it is newer than the bundled catalog.
- Only recommend entries that are in the catalog. Do not invent projects, star counts or features.

## Steps

1. Find out, from the conversation or with at most two short questions:
   - the TV brand and system (Chinese Android TV such as Xiaomi or TCL, Google TV or other Android TV, Fire TV, LG webOS, Samsung Tizen, Roku);
   - what they have: only a phone, a computer, or a computer with an AI coding agent;
   - whether they accept root (default: no);
   - what bothers them: the home screen, boot ads and pop-ups, YouTube ads, or telemetry.
2. Pick two or three entries that fit, preferring recently updated ones and ones marked undoable, and say why each fits in one sentence.
3. If they only want a new home screen, a launcher is enough. If they want boot ads and pop-ups gone, point to a cleanup tool for their brand or to DNS blocking, since a launcher alone does not remove them.
4. Before any change, remind them briefly:
   - back up the app list and keep the restore commands; disabling (`pm disable-user` or `pm uninstall --user 0`) can be undone, deleting system files cannot;
   - change a few things at a time, because a few TVs have been stuck at the logo after system apps were disabled;
   - system updates can bring ad components back;
   - root can void the warranty and most exploits are patched on new firmware;
   - only install APKs from the project's official releases or F-Droid.
5. Do not help find live TV playlists, APKs that unlock paid content, or tools that bypass DRM. The list does not include them.

## Output

Reply in the user's language. Keep it short: the picks with links and one-line reasons, then the safety reminders in two or three lines.
