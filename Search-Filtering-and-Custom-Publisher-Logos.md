## Global Search & Smart Filters
- **Global Search Bar**: Instant search across comic titles, series, publishers, writers, artists, and release years.
- **Status Filters**: Filter by **Unread**, **In Progress**, or **Completed**.
- **Publisher Filters**: Filter reading lists or library views by specific publishers.
- **Sorting Options**: Sort by Alphabetical (A-Z / Z-A), Issue Number, Publication Date, or Date Added to Library.

## Custom Publisher Logos
Publisher logos appear on publisher cards throughout the interface.
- Logos are stored on disk in the `logos/` directory:
  ```text
  logos/
  ├── Marvel/
  │   └── logo.png
  ├── DC Comics/
  │   └── logo.svg
  └── Image Comics/
      └── logo.jpg
  ```
- **Supported Formats**: `.png`, `.jpg`, `.jpeg`, `.svg`, `.webp`.
- **How to Add**:
  - **Method 1 (UI)**: Long-press any publisher card and click **Change Logo** to upload.
  - **Method 2 (Filesystem)**: Create a folder inside `logos/` matching the publisher name and place your image inside.
- If no custom logo is uploaded, Comics Now! automatically generates a colored brand badge using the publisher's initial letter.
