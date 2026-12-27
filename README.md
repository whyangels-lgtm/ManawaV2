# MANAWA v5 | Android PWA development build

A redesigned GitHub Pages-ready version with warmer visual styling, responsive portrait/landscape practice player, Today/Practice/Library/My space screens, 150 draft pose records, and 50 sequence families with 350 timed variants.

## Publish
1. Extract the ZIP and upload **all its contents** into the root of a GitHub repository.
2. In Settings > Pages choose **Deploy from a branch**, `main`, `/ (root)`.
3. Open the HTTPS GitHub Pages address in Android Chrome. Use Chrome's install / Add to Home screen option if offered.

## Image contract
`data/image-manifest.json` lists **all 150 permanent filenames**, one per pose. Every pose also has `image: "assets/poses/<pose-id>.webp"` in `data/poses.json`. When artwork is approved, save its individual WebP file to that path without changing any JavaScript. The app will then show the illustration in the practice player; missing art stays visibly pending. This avoids mismatched or duplicate images. Only 3 art assets are included now.

## Important limitations
- This is a development build, not a verified final product. Yoga instructions and transitions require qualified instructor review.
- The Android device layout, PWA installation, offline caching and real-time timer have not been tested on a phone.
- Sequence timing is approximate (within 60 seconds). There is no automatic pose substitution or custom sequence editor in this build.
- Google Fonts are an optional online enhancement; system font fallbacks remain available offline.

Visuals in this file were generated with Microsoft Copilot.
