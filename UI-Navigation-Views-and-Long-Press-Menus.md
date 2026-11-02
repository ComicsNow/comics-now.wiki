Comics Now! features responsive touch controls and context menus accessible via right-click (desktop) or long-press (touch devices):

## Comic Card & Viewer Typography Hierarchy
Comics Now! applies modern comic editorial typography rules across comic cards, list views, search results, and reader headers:
- **Strict 2-Line Hierarchy**:
  - **Line 1 (Series & Issue Number)**: Rendered in punchy, high-contrast Anton condensed display typography (`{Series} #{Number}`).
  - **Line 2 (Story Title Subtitle)**: Displays the genuine narrative or story arc title (e.g., *"The Court of Owls"*, *"Knightfall Part 1"*).
  - **Zero Filename Leakage**: Technical filenames (e.g., `Batman_001_(2011)_(Digital)_(Zone-Empire).cbz`) are completely filtered out of subtitle candidates. If a comic does not have an explicit story arc title, Line 2 is left cleanly empty rather than displaying file extensions or redundant series names.
- **Electric Blue Focus Halos**: Card selection states, keyboard focus, and multi-select modes feature high-contrast electric blue halos (`ring-2 ring-blue-500/80 shadow-[0_0_15px_rgba(59,130,246,0.35)]`) inspired by modern DC Comics design language.

## Library Card View (Long-Press Actions)
- **Rescan Folder**: Triggers an immediate rescan of that specific library path.
- **Edit Library**: Modify display name or storage paths (Admin only).
- **Remove Library**: Detach library mapping from the server (Admin only).

## Publisher View (Long-Press Actions)
- **Mark All as Read**: Marks all series and issues from this publisher as read.
- **Mark All as Unread**: Clears read progress across the entire publisher catalog.
- **Change Logo**: Upload or replace the publisher's cover logo (Admin only).

## Series View (Long-Press Actions)
- **Mark Series as Read / Unread**: Toggle progress for every issue in the series.
- **Add Series to Reading List**: Appends all comics in the series to a reading list.
- **Download Series**: Queues every issue in the series into the offline download manager.

## Comic Card View (Long-Press Actions)
- **Mark Read / Unread**: Toggles read status badge.
- **Add to Reading List**: Adds the issue to an existing or new reading list.
- **Download for Offline**: Caches the comic in local IndexedDB.
- **View Details**: Opens the Comic Summary modal.
- **Generate Guided View**: Triggers AI panel detection (Admin only).

## Comic Summary / Details Modal
Opening a comic's details reveals:
- Full cover art preview, title, issue number, publication date, creators, and synopsis.
- **Read / Viewer Button**: Launches the reader at your last read page.
- **Manga Button**: Quickly toggles the comic's reading direction between LTR and RTL.
- **Metadata Button**: Opens the metadata editor.

## Editing Singular Comic Metadata
In the Metadata Editor:
- Edit issue number, volume, publication date, creators (Writer, Penciller, Colorist), summary, and notes.
- Click **Search ComicVine** to auto-match and populate fields automatically.
- Choose metadata destination: **Sidecar XML**, **Database Only**, or **Archive Write-Back**.

## Adding Local Comics (Client-Side Reader)
- Click the **Add Device Library** card on the **Libraries** root view to select a folder of `.cbz` / `.cbr` files from your phone, tablet, or PC.
- Selected archives are cached directly in IndexedDB as persistent `Blob`s (**Saved on Device**) with a live background sync progress banner (`#device-library-sync-toast`) and in-place card counters, so the browser never re-prompts for file permissions on subsequent visits.
- Same-named folders are automatically deduplicated, and when both a server library and a local Device Library are present, the app stays on the **Libraries** root view so both collections remain accessible.
- Files are parsed entirely client-side using WebAssembly (`jszip` / `node-unrar-js`) with zero server uploading.

## The User Pill
Located in the bottom-left corner of the interface:
- Displays user avatar, email initial, and active role (`Admin` or `User`).
- Displays active device name.
- When an admin is impersonating another account, turns amber with an **"Exit Impersonation"** shortcut.
- Clicking the pill opens user profile preferences, device manager, and sign-out.
