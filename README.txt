ROYALX v1.1.3 — LOCAL-ONLY APP

This build adds easier free image dragging in the Decorative Graphics Studio, a Minimize control for full-screen preview, and double-tap/double-click placement saving. Existing placement controls and local storage keys are retained.

ROYALX v1.0.0 — LOCAL-ONLY FOUNDATION

This is the official ROYALX starting baseline, built from the available NEXVAULT 13.0.2 local-only source ZIP.

IDENTITY
- App name: ROYALX
- Version: 1.0.0
- Storage: local-only; no cloud sync/Firebase
- Repository intended: ROYALX (separate from the NEXVAULT repository)

INCLUDED FOUNDATION
- Rebranded ROYALX interface and PWA identity.
- Purple liquid-glass visual theme.
- Five-item bottom navigation: Home, Profiles, Library, Ranking, More.
- More menu routes to Royal Queen & Awards, Online Video Library, Video Search, Games Arcade, and Settings & Customization.
- Existing NEXVAULT 13.0.2 features and local data schema retained where possible. Internal storage/database keys are intentionally preserved for compatibility.

IMPORTANT LIMITATIONS
- This is the starting foundation, not the complete final ROYALX specification.
- The advanced Visual Customization Studio image-layer editor and full-screen drag placement are not included yet.
- The approved decorative Lady 01/02/03 image assets are not included in this baseline ZIP.
- Personal browser data (PIN, uploaded profile photos, videos, rankings, URLs, and settings) is not bundled. Export/import compatible settings backup where available; IndexedDB video blobs are not included in JSON backup.
- Online Video Library stores source URLs and metadata; it does not download or upload remote video files.
- Static checks are not a substitute for testing on the target Android browser.

GITHUB PAGES
1. Extract this ZIP.
2. Upload the files and folders inside it to the root of the separate public GitHub repository named ROYALX.
3. Commit to main.
4. In Settings > Pages choose Deploy from a branch, branch main, folder /(root), then Save.
5. The expected live URL format is https://YOUR-USERNAME.github.io/ROYALX/.

ROYALX v1.0.0 is the official project starting point. Future changes should preserve existing working features and user data unless explicitly requested.


ROYALX v1.1.1 repair notes
- Restores exactly five bottom navigation destinations: Home, Profiles, Library, Ranking, More. Other sections remain available from More.
- Adds a two-workspace Decorative Graphics Studio: Adjustments and Drag & Drop.
- Keeps decorative image settings in a separate local key: royalx_decorative_graphics_v1.
- Keeps existing ROYALX profile/media/PIN storage keys and IndexedDB image store; no app-data reset or migration is performed.
- IndexedDB is opened without forcing an older version, to avoid VersionError when an existing profile-image database is newer.

ROYALX v1.1.2 — DECORATIVE PLACEMENT & PERSISTENCE FIX
- Decorative images are now always attached to the selected section or subsection; fixed-to-screen placement is disabled.
- The section picker explicitly labels the Home page as Home; Settings remains available in the section list.
- The placement editor shows a dotted boundary around the image while positioning. This boundary is not part of the saved image.
- Subsection target IDs are created before saved placements are rendered on startup, so placements can be restored after reopening.
- Decorative Graphics Studio state is saved in its own IndexedDB database (royalx_graphics_storage_v1), with the existing localStorage key retained as a fallback. No profile, media, PIN, ranking, or other app database is cleared or migrated.
- Image adjustment controls persist when changed; placement coordinates and target are persisted when Save image placement is pressed.
- Browser storage is origin-specific. Reopen ROYALX from the same site address/browser profile where the images were saved; changing origin or clearing browser/site data can make browser-local images unavailable.
- Static validation passed; Android device/browser interaction testing has not been performed in this build environment.
