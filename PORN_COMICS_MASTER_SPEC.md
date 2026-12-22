# ROYALX Porn Comics — Locked Master Specification

This is the complete requested scope. All items are selected for the project. The implementation notes in `PORN_COMICS_ADD_ONLY_NOTES.txt` identify which items are already implemented in this package and which remain planned work; selected does not mean every item is already complete.

## Preservation rule — non-negotiable
- Add the Porn Comics module under More.
- Do not remove, redesign, replace, or alter existing ROYALX features, images, app data, UI, layout, or structure beyond the minimum additive integration needed to expose the new module.
- Use independent module storage and settings. Never migrate, clear, overwrite, or reuse existing ROYALX stores for Porn Comics data.
- Build and deliver a separate ZIP. Never overwrite the original archive.

## Default character roster
- Indian (16): Savita Patel (Savita Bhabhi), Velamma Lakshmi, Veena, Priya Rao, Meghna, Seema, Ambika Bajaj, Miss Rita, Sherlyn, Maya, Kammo Bai, Shobha, Annie, Aanya Mehta, Riya Malhotra, Nisha Kapoor.
- International (8): Vampirella, Little Ego, Oh, Wicked Wanda, Barbara, Inanna, Batman, Wolverine.
- Western (7): Wonder Woman, Catwoman, Batgirl, Harley Quinn, Poison Ivy, Jean Grey, Black Widow.
- The supplied names total 31, not 30: 16 + 8 + 7. Batman and Wolverine are separate entries.

## Character profiles and cards
- Every default and newly created character receives a profile card.
- Create, edit, duplicate, delete, pin, unpin, favorite, hide, unhide, archive, restore, reorder, and search profiles.
- Profile details, notes, series/comic counts, pages, read/unread counts, progress, recent activity, and favorites.
- Poster, detailed, and compact layouts; per-card theme, background, shape, border, image crop/position, typography, effects, presets, preview, undo/redo.
- Each card and profile editor has **Choose Image** and **Paste Image**.
- Choose Image opens Google Images in the available browser (Samsung Internet where the device/browser handoff permits), searching `<character name> xxx hot portrait`. A user-selected image is applied through local image selection or clipboard paste. Cross-origin search result pages cannot be silently imported by the app.
- Paste Image uses the clipboard image when browser permissions/support permit, with a paste-event fallback.
- Persist profile image blobs in the Porn Comics module's own IndexedDB store.

## Series
- Create, rename, describe, cover, add/remove comics, reorder, move comics, favorite, hide, archive, restore, search, sort, filter, and track series progress/counts.

## Comics and imports
- Import comic files into ROYALX-managed local storage, independent of original file location.
- Store title, cover, character, series, description, page count, import date, status, progress, favorite, and last-read metadata.
- Rename, edit, replace cover, move, duplicate, delete, favorite, mark read/unread, and add to Read Later.
- Offline access, safe handling of missing/damaged files, and bulk import/move/delete/archive/restore/favorite/read-state actions.

## Reader
- Full-screen reader, page-by-page navigation, vertical scrolling, zoom, fit-to-screen/width/height, page counter, progress, resume, full-screen, history, reading direction, and dark reading interface.
- Automatically save progress and resume at the last position.

## Search and collections
- Search characters, series, comic titles, and descriptions.
- Sort by name, added/opened/read date, progress, comic count, and page count.
- Filter read, unread, in-progress, favorites, pinned, hidden, archived, and Read Later.
- Favorites, Recently Opened, Reading History, Continue Reading, Read Later, and Completed collections.

## Backup, security, and storage
- Backup/restore individual characters, collections, and the complete module, including comics, covers, profile images, progress, favorites, and organization.
- Independent PIN lock with enable/disable, PIN change, confirmation, manual lock, auto-lock timeout, lock-on-exit, and protected character/series/comic items.
- Storage dashboard by section, character, series, and comic; show sizes, missing/damaged files, and safe cleanup.

## UI
- Premium dark theme, card-based dashboard, attractive covers, responsive mobile layout, smooth navigation, clear empty states, and confirmations for destructive actions.

## Delivery and QA
- Keep the new module isolated and additive.
- Test import, offline open, progress persistence, app restart, moving, backup, restore, PIN behavior, image selection/paste, and mobile browser behavior.
- Provide an updated ZIP and disclose any unsupported formats or unverified browser behavior.


## v1.8.0 Glass UI additions
- 3D glassmorphism design is scoped only to the Porn Comics page and its inner subsections.
- Existing app-wide UI and other sections remain unchanged.
- Character portrait images render from the module's separate IndexedDB file store.
- Choose Image opens Google Images using the character name plus `xxx hot portrait`.
- Paste Image uses Clipboard API image read with an in-page paste fallback.
