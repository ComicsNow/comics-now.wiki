## Global Search & Smart Filters
- **Global Search Bar & Field Selector**: Instant search across your library with a field filter selector (**All Fields**, **Title**, **Series**, **Publisher**, or **Character**) enforced across both client and server (`GET /api/v1/search?query=...&field=...`).
- **Multi-Tier Relevance Ranking**: Search results are automatically ordered by relevance tier (exact match $\rightarrow$ prefix match $\rightarrow$ whole-word match $\rightarrow$ series/title match $\rightarrow$ synopsis/character substring match) before alphabetical tie-breaking.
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
