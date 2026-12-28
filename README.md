# MANAWA v9 Android development build

This is a reconstructed, functional development build based on the available MANAWA v3 source and the supplied design reference. It is **not** a verified patch of the unavailable v8 ZIP. Includes 50 pose records available in the recovered v3 source and the source sequence library embedded in `index.html`; it does not claim the previously described v7 timing corrections are incorporated.

## GitHub Pages
Upload the **contents** of this folder to the repository root. Settings > Pages > Deploy from branch > main > /(root). Open the Pages URL in Android Chrome. Clear old installed app/site storage if a previous service worker keeps serving stale files (this also removes local preferences; export backup first).

## Functionality
Today, Practice, Library, Saved, Settings; duration selection, pose exclusions, practice timer, local preferences and history. Offline shell caching uses service-worker.js. Image paths reserved in `data/image-manifest.json`; images not included. Installability requires proper icons and HTTPS; GitHub Pages provides HTTPS.

## Known limitations
Actual Android Chrome portrait/landscape and offline interaction testing not completed. Sequence guidance is draft, not yoga-instructor approved. Maramataka/moon calculation is astronomical approximation, not a verified cultural calendar. Sound ambience and complete image assets are not included. Sequence timing may not reflect the latest previously reported v7 revisions. Do not market as a finished wellness product.

## Asset policy
Individual WebP image for each included pose at `assets/poses/<pose-id>.webp`. Missing art should not block text-based practice. The remaining 100 pose records and latest v7 sequence timing data were not available in the recovered files and must be restored before claiming the full 150-pose library.

Visual in this file was generated with Microsoft Copilot (source artwork in earlier project versions; this package does not include generated artwork).
