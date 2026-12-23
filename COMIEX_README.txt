ROYALX COMIEX — Champagne Gold Elite

This build replaces the old Porn Comic section with COMIEX and removes the former Suck It Fuck As It / 3D Simulation Studio section.

COMIEX is styled by CSS rules scoped only to #page-porn-comics. The rest of the ROYALX stylesheet and UI are not themed by this module.

COMIEX uses the existing isolated IndexedDB database name royalx_porn_comics_v1 (state and files stores). The database was intentionally not deleted or renamed, so existing local COMIEX/Porn Comics records and images in that browser profile are not erased by this ZIP. The build does not access or modify ROYALX's other app databases.

Character cards provide Choose Image (opens Google Images with the character name plus "xxx hot portrait"), Paste Image (clipboard image where browser permissions allow, with paste fallback), and Select downloaded image (device file picker). Profile images are stored in the module's own IndexedDB files store. Newly created character profiles receive the same controls and tag.

Existing module functionality retained includes character create/edit/delete, favourite/pin/hide/archive, series management, comic import/read/progress, module PIN lock, auto-lock settings, and module-only backup/restore.

Important limitations:
- The PIN is a local UI access gate, not encryption of stored files.
- Browser clipboard read requires a secure context and permission; the fallback paste field is provided.
- Google Images does not automatically transfer a chosen result back to the app. Choose an image, copy it or download it, then use Paste Image or Select downloaded image.
- Browser/device storage can be cleared by the user or operating system; use the module backup feature regularly.
- This ZIP does not migrate or erase existing browser IndexedDB data. Keep a separate backup before replacing an installed app build.
