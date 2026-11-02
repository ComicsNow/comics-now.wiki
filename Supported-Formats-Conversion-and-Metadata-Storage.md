## Supported Formats
- **CBZ (`.cbz`)**: Standard ZIP archive containing image files (`JPG`, `PNG`, `WEBP`, `GIF`).
- **CBR (`.cbr`)**: RAR archive containing image files.
- **PDF (`.pdf`)**: Adobe Portable Document Format.

## Automatic PDF & CBR Conversion to CBZ
In **Settings → Comics Defaults → Allowed Library Formats**:
- **Convert PDF to CBZ**: When a `.pdf` is placed in `comicsLocation`, the scanner invokes `pdftoppm` to extract PDF pages at native resolution and packages them into a `.cbz` archive.
- **Convert CBR to CBZ**: When `allowed_formats` is set to `"cbz"`, the scanner uses `unrar` to extract `.cbr` RAR archives in `comicsLocation` and repacks them into store-only `.cbz` archives for faster extraction and lower memory usage.
- **Independent Source Retention (`Keep` by Default)**:
  - **Original CBR Files After Conversion** (`delete_cbr_after_conversion`): Defaults to **Keep CBR Originals (`false`)**. Can be switched to **Delete CBR After Conversion (`true`)** to automatically remove the source `.cbr` once the `.cbz` is verified.
  - **Original PDF Files After Conversion** (`delete_pdf_after_conversion`): Defaults to **Keep PDF Originals (`false`)**. Can be switched to **Delete PDF After Conversion (`true`)** to automatically remove the source `.pdf` once the `.cbz` is verified.
  - When originals are kept on disk, the scanner automatically detects existing sibling `.cbz` files and skips redundant re-conversion on subsequent library scans.

## The 3 Metadata Storage Options
When saving metadata in Comics Now!, you can choose where tags reside:

1. **Sidecar (`.ComicInfo.xml`) [Default]**:
   - Creates an XML file alongside the comic: `Spider-Man 001.ComicInfo.xml`.
   - **Pros**: 100% non-destructive. Preserves original comic file checksums, modification dates, and read-only storage mounts.
2. **Database-Only (`db`)**:
   - Stores metadata strictly in SQLite (`comics.metadata`).
   - **Pros**: Zero disk writes to your comic library. Perfect for read-only NAS mounts (`:ro`).
3. **Archive Write-Back (`archive`)**:
   - Repacks `ComicInfo.xml` directly inside the `.cbz` archive using native zip tools.
   - **Pros**: Truly portable. If you copy the CBZ to a tablet or external reader, all metadata travels inside the file.
