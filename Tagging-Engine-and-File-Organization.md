Comics Now! includes an integrated tagging microservice powered by a dedicated Python backend (`tagger/app.py`).

## Multi-Source Metadata APIs
The tagger queries the following providers:
- **ComicVine**: Full issue details, writer/artist credits, character appearances, and volume numbers.
- **Metron**: Community-maintained open comic database.
- **Grand Comics Database (GCD)**: Comprehensive historical comic archive.
- **Goodreads & Amazon**: Ideal for trade paperbacks, graphic novels, and ISBN lookups.
- **Google Books, Blackwells, Waterstones, LCG**: Supplemental publisher and store indicia.

## Web URL Tagging & Gemini AI Synthesis
Comics Now! supports direct one-click tagging from any web URL:
- **Universal URL Extraction**: Paste any link from League of Comic Geeks, ComicVine, Marvel Fandom, DC Database, Wikipedia, Goodreads, Amazon, or comic publisher stores directly into the tagger UI or via API endpoint `POST /api/v1/metadata/extract-from-url`.
- **Markdown Web Scraper**: Utilizes Jina Reader (`r.jina.ai`) to extract clean, ad-free semantic markdown from web pages without requiring brittle site-specific DOM scrapers.
- **Gemini AI Structured Extraction**: Extracted web markdown is processed by Google Gemini AI (such as `gemini-2.5-flash`), synthesizing canonical ComicInfo fields: Series, Issue Number, Volume, Story Title, Publisher, Imprint, Publication Date (Year, Month, Day), Issue Synopsis, Creators (Writers, Pencillers, Inkers, Colorists, Letterers, Cover Artists, Editors), Characters, Teams, Locations, and Genres.
- **Daily Quota Tracking**: The UI features an integrated Google Gemini daily usage counter (`#ct-gemini-daily-used`) calibrated against the 1,000 requests/day free tier, providing live visual feedback on remaining quota and automatic midnight reset tracking.
- **AI Agent Automation**: Fully accessible through native MCP tools `tag_comic_from_url` and `extract_metadata_from_url`.

## Multi-Source Synthesis & Manual Staging Modal
When tagging complex issues across divergent sources (e.g., ComicVine having full artist credits while GCD holds precise historical release dates and Goodreads provides graphic novel summaries):
- **Weighted Field Synthesis (Gemini & Non-Gemini)**: Automatically combines the most authoritative metadata fields from multiple scraping passes into a cohesive ComicInfo dataset. In the Manual Search Staging Modal, staging 2 or more candidates synthesizes fields via `POST /api/v1/metadata/synthesize` using Google Gemini AI when enabled, or deterministically via priority/union rules (`synthesizeMetadataDeterministic`) when Gemini is disabled.
- **Visual Selection Feedback**: Selecting a candidate in manual search highlights the card with an **`✓ Applied`** badge and green ring, while cover preview clicks (`#cover-preview-modal`) are isolated from unsaved-changes warnings.
- **Side-by-Side Staging Modal**: Preview proposed changes side-by-side with current file metadata. Inspect field differences before committing writes to your library.
- **Target Selection**: Save synthesized tags to **Sidecar XML (`.ComicInfo.xml`)**, **Database Only**, or **Archive Write-Back** directly into the CBZ archive.

## Grand Comics Database (GCD) & Cover Cascade
Comics Now! includes full native support for querying the **Grand Comics Database (GCD)** — one of the largest non-profit historical comic archives:
- **Authentication**: Optional GCD login credentials can be supplied under **Tag Comics Now! → Settings & Sources** to unlock member queries and higher rate limits.
- **Tiered Rate Limiting**: The tagger automatically respects GCD's request throttling rules with automatic backoff and local disk caching to prevent API bans.
- **3-Step Cover Cascade**: When identifying covers, the engine executes a prioritized multi-tier cascade:
  1. **Primary**: High-resolution scans from **ComicVine**.
  2. **Secondary**: Community scans from **Metron**.
  3. **Fallback Archive**: Historical scans from **GCD**.
  If a release lacks a cover on ComicVine or Metron, GCD fills the gap automatically.
- **Metadata Sanitization**: Synopses and issue descriptions scraped from online sources are sanitized automatically, stripping promotional bookstore sales ads, ISBN dump lines, and distributor placeholders before writing to your database or ComicInfo.xml sidecars.

## Service Port
The tagger listens on port `5000` by default — configurable via the `APP_PORT` environment variable (`APP_HOST` defaults to `0.0.0.0`). When embedded, Comics Now! spawns the tagger and proxies to it; change the port under **Tag Comics Now! → Settings & Sources → Service Port** and the app will spawn and proxy to the new port. For a standalone or sidecar tagger, set `APP_PORT` and point Comics Now! at the same port, or set `TAGGER_SERVICE_URL` (or `taggerServiceUrl` in `config.json`).

## The Tag Comics Now! UI & Matching Workflow
1. Open the **Tag Comics Now!** panel from the top bar.
2. Select a comic or folder to inspect.
3. The engine extracts the cover image, computes an image perceptual hash (`imagehash`), and matches it against online covers.
4. **Side-by-Side Review**: Displays the candidate match, match confidence percentage, publication year, and cover art.
5. Click **Apply Tags** to confirm.

## Automatic Renaming & Moving
In the **Tag Comics Now!** panel → **Management** tab → **Name** / **Folder** sub-tabs, configure automated file organization rules:
- **Naming Pattern**: `{Series} #{Number} ({Year})`
- **Folder Pattern**: `{Publisher}/{Series} (v{Volume})/`
- When enabled, applying tags automatically moves and renames the file on disk into a clean, uniform directory tree.
