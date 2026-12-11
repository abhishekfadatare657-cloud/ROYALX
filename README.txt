ROYALX v1.0.0 — LOCAL-ONLY STARTER BUILD

This ZIP is a fresh ROYALX-branded build based on the latest NEXVAULT source ZIP available in the Library (NEXVAULT 13.0.2 Local-only Profile Image Fix). It retains the source app's existing feature modules, page IDs, app data schema and IndexedDB database names. It adds the ROYALX identity, purple liquid-glass styling, and five-item bottom navigation with the remaining sections under More.

FEATURES RETAINED FROM THE AVAILABLE SOURCE
- Battery lock and five-tap PIN reveal.
- Profiles, profile photo upload/paste, profile image IndexedDB.
- Media Library and local video IndexedDB.
- Games Arcade / Queen's Guess.
- Royal Queen and six Royal Awards.
- Royal Ranking, periods, podium, points, journal, undo/reset/export.
- Video Search shortcuts.
- Online Video Library, source-hosted playback attempts and locally saved URL metadata. No online video files are downloaded or uploaded.
- Settings, appearance customization, backup/import and updater.
- Offline PWA/service worker.

IMPORTANT SCOPE LIMITS
This is ROYALX v1 built from the latest source ZIP currently available in the Library, not from the missing v13.1.0 Glassmorphism Customizer package. Therefore it does not yet include the later Visual Customization Studio image-layer system (unlimited bars, exact-section drag placement, full-screen editor, per-layer opacity/size, Move Forward/Backward), nor the three separately approved Lady background images; those exact assets were not present in the source ZIP. These must be integrated in a later verified build rather than falsely claimed as included.

PERSONAL DATA
The ZIP contains application code and bundled assets, not private browser data. Profile records, uploaded images, local videos, PIN, rankings and settings remain in browser storage and are not embedded in this ZIP. A new GitHub Pages origin has separate browser storage. Export a backup from the old app before migration and import it into ROYALX where compatible. IndexedDB video blobs are not part of the JSON settings backup and may need separate handling. Never commit private backups or private media to a public repository.

LOCAL-ONLY / PRIVACY
No Firebase or cloud sync is included. App metadata and local media remain on-device. Online Video Library stores only source URLs and metadata; it does not download or upload the remote video. Sites may block iframe playback or require unsupported login/DRM; ROYALX does not bypass such restrictions.

DEPLOY
1. Create a separate GitHub repository named ROYALX.
2. Extract this ZIP and upload the contents inside it to the repository root.
3. Enable GitHub Pages from main / root.
4. Open the deployed site and verify on the target Android browser.
5. Keep the old NEXVAULT site untouched until you have verified ROYALX and imported any compatible backup.

This is a browser PWA, not an Android APK. Static checks are not a substitute for live Android device testing.


PWA INSTALL FIX v1.0.1: Added 192x192 and 512x512 PNG application icons to the web app manifest and service-worker precache. Upload the extracted ZIP contents to the ROYALX GitHub repository root, replacing the existing files, then allow GitHub Pages to redeploy.
