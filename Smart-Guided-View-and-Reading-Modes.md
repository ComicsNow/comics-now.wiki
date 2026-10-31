## How Guided View Works (Deep Learning / ONNX)
Comics Now! features an AI-driven panel detection pipeline:
- Utilizes `onnxruntime-node` with two specialized computer vision models:
  - `western.onnx`: Optimized for Western comic layouts (left-to-right, top-to-bottom).
  - `manga.onnx`: Optimized for Japanese manga layouts (right-to-left).
- Analyzes page contrast, borders, and margins to compute exact panel coordinates (`[x, y, width, height]`) and speech bubble regions.

> [!NOTE]
> **Automated Guided View Buttons Removed**: The continuous automated guided view toggle buttons (which walked through panels sequentially on autopilot) have been removed from the reader interface, as automated sequential traversal was not good enough across complex, artistic comic layouts, non-linear page flows, and dynamic splash pages.
>
> **Interactive Panel Zoom & Bubble Zoom Remain Active**: Precision interactive zoom remains fully supported and active! Readers can tap directly on any detected panel (**Panel Zoom**) to zoom into it with smooth animation, or tap speech balloons to focus with high magnification (**Bubble Zoom**). In Manga mode, dedicated toolbar buttons provide on-demand Bubble Zoom and dual Panel Zoom controls with direct dialogue bubble priority and adaptive touch hit tolerance.

## Modal Serverless GPU Acceleration (Cloud GPU Speedup)
While local CPU detection runs smoothly on modern desktop processors, analyzing hundreds of pages with deep learning neural networks can take 30–60 seconds per issue on low-power servers, NAS hardware, or a Raspberry Pi.

Comics Now! supports offloading panel and dialogue bubble detection to cloud **NVIDIA T4 GPUs** via [Modal](https://modal.com):

| Feature | Local CPU Inference (ONNX) | Modal Serverless GPU (T4) |
| :--- | :--- | :--- |
| **Speed per Comic (24-32 pages)** | ~30 – 60 seconds | **~1 – 3 seconds** |
| **Local CPU Load (Raspberry Pi)** | 100% (High thermal load) | **≤ 50% (Cool & responsive)** |
| **Parallel Comic Processing** | 1 at a time (Sequential) | **2 comics simultaneously** |
| **Failure Handling** | N/A | **Automatic fallback to local CPU** |

### Modal Free Tier & $30 Monthly Compute Credits
Every Modal account includes **$30.00 of recurring free compute credits every calendar month**. Because a single comic costs approximately **$0.0005 to $0.001** of GPU compute time, Modal's free allowance enables analyzing **30,000+ comic pages (~1,500+ issues) each month completely free**.

### How to Add a $30 Budget Cap (Preventing Unexpected Charges)
To guarantee that you never incur unexpected charges on your credit card beyond Modal's free compute credit:

1. Log into your [Modal Dashboard](https://modal.com).
2. Navigate to **Settings → Billing / Usage** (or **Workspace Settings → Usage Limits**).
3. Under **Monthly Spending Limit**, enter:
   ```text
   $30.00
   ```
4. Set email notification alert thresholds (e.g. at **50%**, **80%**, and **100%**).
5. Click **Save Changes**.

Once this hard limit is reached, Modal immediately halts cloud function invocations instead of charging your card. Comics Now! detects the spend limit via live telemetry, displays a warning badge in the Admin UI, and automatically reverts to local CPU detection without interruption.

> [!WARNING]
> **User Responsibility & Billing Safeguards**: It is strictly your responsibility to configure your spending limits in your Modal account dashboard and monitor your usage. Comics Now! provides automated budget monitoring and safe fallbacks to local CPU, but cannot control third-party billing accounts or guarantee that third-party services will not bill you if you choose not to set a spend limit or configure a higher limit.

### Step-by-Step Setup in Comics Now!
1. **Generate API Credentials**:
   - In your Modal dashboard, go to **Settings → API Tokens**.
   - Click **New Token** to generate a **Token ID** (`ak-...`) and **Token Secret** (`as-...`).
2. **Configure via Web Admin UI**:
   - Open Comics Now! and go to **Settings → Guided View**.
   - Check **Use Modal GPU Acceleration**.
   - Enter your **Token ID** and **Token Secret** (leave Environment as `main`).
   - Click **Test Connection** — this validates your API credentials and fetches your real-time Modal credit balance.
   - Click **⚡ Initialize Modal GPU Environment** — this performs a one-time deployment, creating a persistent Modal Volume (`comics-now-models`) and uploading the neural network models.
   - Under **Processing Concurrency**, select **2 Comics in parallel (Modal GPU)**.
   - Click **Save Settings**.
3. **Alternative: Environment Variables (`.env` or Docker Compose)**:
   ```bash
   MODAL_TOKEN_ID="ak-..."
   MODAL_TOKEN_SECRET="as-..."
   MODAL_ENVIRONMENT="main"
   ```

### Live Telemetry & Balance Monitoring
In **Settings → Guided View**, Comics Now! displays a real-time status card showing:
- **Available Credit**: Remaining free monthly allowance.
- **Total Credits**: Overall account credit allotment ($30.00).
- **Metered Cost**: Cloud GPU compute incurred during the active billing cycle.
- **Billed Cost**: Any billed amount (remains $0.00 when the $30 cap is enforced).

## Admin-Generated, Community Shared
- Panel detection is computationally intensive. Therefore, **generating Guided View is an Admin privilege** (via the comic card long-press menu or Comic Summary page).
- Once computed, the panel maps are saved permanently in the database.
- **Every user** with access to that comic can then read it in Guided View with zero performance overhead.

## Reading Modes
Switch between reading modes instantly in the reader overlay:
1. **Standard Mode**: Single page view with left/right page flipping.
2. **Continuous Mode**: Infinite vertical scroll down all pages (ideal for webtoons and mobile phones).
3. **Manga Mode**: Right-to-left reading flow with reversed navigation touches, dedicated Bubble Zoom button, and dual Panel Zoom button.
4. **Interactive Panel Zoom**: Tap directly on any detected panel to zoom in smoothly. *(Note: Automated guided view sequence buttons have been removed as automated stepping was not good enough across diverse page layouts; interactive tap-to-zoom is the recommended experience).*
5. **Bubble Zoom**: Focuses dynamically on dialogue balloons for easy reading on small phone screens, with adaptive hit tolerance and direct tap priority.
6. **Hot Zoom**: Automatic pan-and-scan focusing on active narrative areas.

## Display & Viewport Controls
- **Fit to Height**: Scales page height to 100% viewport height.
- **Fit to Width**: Scales page width to 100% viewport width.
- **Orientation Lock**: Portrait, Landscape, or Auto Dual-Page Spread.
- **Full Page Overview**: Double-tap in zoom mode to return to full page overview.
- **E-Ink Anti-Ghosting Mode**: Toggle in the fullscreen toolbar cycles **Off → Monochrome → Color**, saved per device (Kindle, Kobo, Onyx Boox, and PocketBook are auto-detected on first visit). **Monochrome** applies a grayscale + contrast filter for black-and-white e-readers; **Color** boosts saturation for color e-paper displays. Both modes disable animations and flash the screen black on each page turn to prevent ghosting.
- **Cinema Pan (Spreads)**: In Fullscreen, wide double-page spreads pan across automatically when they overflow the screen, starting once per displayed page (a re-render never restarts a pan you've stopped; navigating away and back re-arms it). A **Cinema Pan Spread** badge indicates the spread — tap it to toggle panning manually; spreads that already fit the screen don't pan.

## Fullscreen Thumbnail Filmstrip & Scrubber
When reading in fullscreen mode on touch tablets, phones, or desktop monitors:
- **Horizontal Thumbnail Filmstrip**: Displays a touch-scrollable visual reel of all page thumbnails across the comic, allowing you to visually scan chapters, splash pages, and covers without leaving the reader.
- **Precision Page Scrubber**: A bottom slider bar that lets you jump across 100+ pages smoothly with real-time page number feedback.
- **Persistent Header Controls**: Fullscreen mode keeps the comic title and close/exit buttons permanently accessible at the top edge with calibrated z-index layering so zoom overlays never obscure navigation.

## Authoring & Editing Guided View with GVE Now!
While Comics Now! automatically extracts panels and dialogue balloons via deep learning (`manga.onnx` and `western.onnx`), you can inspect, author, and fine-tune panel coordinates using the official companion application: **[GVE Now! (Guided View Editor)](https://github.com/ComicsNow/gve-now-editor)**.

### Key Features:
- **Visual Bounding Box Canvas**: Interactive editor allowing you to draw, resize, snap, and nudge panel borders and speech bubbles with 1:1 pixel accuracy.
- **Reading Order Sequencing**: Drag-and-drop sequencing to adjust panel transitions (critical for complex multi-tier layouts, splash pages, and non-linear storytelling).
- **Direct Database & Cache Integration**: Points directly at your Comics Now! installation via `comicsNowRoot` in `config.json` — shares the SQLite database, metadata sidecars, and WebP page cache without file duplication.
- **Live Sync to Reader**: Any edits saved in GVE Now! are instantly reflected in the Comics Now! web reader upon page reload.
- **Sidecar Management**: Generates and updates standalone `.guided.json` sidecar files adjacent to your `.cbz` archives, enabling portable guided-view metadata across setups.
- **Import & Export**: Backup panel coordinate maps or share community-authored guided views as clean JSON definitions.

To install and run GVE Now! alongside Comics Now!, follow the instructions in the [GVE Now! Repository](https://github.com/ComicsNow/gve-now-editor).
