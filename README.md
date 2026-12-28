# MANAWA v6 | Mock-up-led Android PWA development build

Rebuild of the supplied visual concept: opening ritual, Today, duration selector, practice player, Savasana, searchable library, pose detail accordions, saved and settings. Responsive phone/tablet layouts.

## Deploy
Extract the ZIP and upload its contents (including index.html, assets, data, css and js) to the root of a GitHub repository. In Settings > Pages choose Deploy from a branch, main, root. Open the HTTPS GitHub Pages URL in Android Chrome.

## Image filenames
All 150 pose IDs and paths are reserved in data/image-manifest.json and data/poses.json. Save future individual illustrations as assets/poses/<pose-id>.webp. The player and detail screen automatically attempt that path, with an honest pending state when the asset is missing.

## Status and caveats
- Contains 150 draft pose records, 50 sequence families and 350 timed variants; no yoga instructor approval.
- Only three individual pose images exist. Botanical and landscape illustrations are decorative.
- Maramataka is explicitly unverified rather than fabricated. Ambience selection is visual only, not a licensed audio player. Savasana is a dedicated screen, with a manual completion button.
- Android installation, offline and rotation behaviour still require real-device testing. This is a development build.

Visuals in this file were generated with Microsoft Copilot.
