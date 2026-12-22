ROYALX PORN COMICS — v1.0.0

This ZIP is a separate build of the ROYALX web app. The Porn Comics module is maintained in its own IndexedDB database (royalx_porn_comics_v1). It does not migrate, clear, or write to other ROYALX data stores.

VISIBLE CONTROLS IN THIS BUILD
- Overview: browse Characters, open Series, import Comics, open quick-access sections, view continue-reading and recently-added lists.
- Characters: search, filter Active/Favorites/Pinned/Hidden/Archived, add, open, Google Images search, clipboard paste, choose a local image, favorite, pin, edit, hide/unhide, archive/restore, delete.
- Series: search, create, edit, open the series comics filter, favorite, archive/restore, delete.
- Comics: search by title/character/series/description, filter by reading status, import PDF and image files, read, favorite, edit title/character/series/status/description, delete.
- Reader: open PDFs in the browser PDF viewer and images in the image reader; mark read or read later; return to Comics. PDF page controls are provided by the browser viewer; an imported image is one page.
- Settings: enable/disable PIN lock, set/change PIN, lock now, inactivity auto-lock (1/5/15 minutes or never), lock when leaving, export/restore full module backup, refresh storage information.

IMAGE WORKFLOW
Choose Image opens a Google Images search for the character name plus “xxx hot portrait”. The web app cannot force Samsung Internet or silently import a cross-origin search result. Save/download the chosen image and use Select downloaded image, or copy the image and use Paste Image. Clipboard read depends on HTTPS and browser permission; an in-page paste fallback is provided.

SUPPORTED IMPORTS
PDF and image files. ZIP/CBZ/RAR archives are not enabled in the import picker because archive extraction is not included in this offline build. Each selected image is stored as a separate comic item.

PRESERVATION
The non-comic application files were compared with the supplied v1.7.0 baseline. Existing files outside the Porn Comics integration and module were retained unchanged. The original uploaded ZIP was not overwritten.

VALIDATION
JavaScript syntax check (node --check) passed. ZIP integrity and file inventory are checked at packaging. A real browser/device interaction test was not available in this build environment; please test on the target phone before replacing a live deployment.
