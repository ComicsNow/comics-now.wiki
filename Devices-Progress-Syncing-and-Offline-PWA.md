## How Device Tracking Works
- Every client browser generates a persistent, unique device identifier (`deviceId`) stored in `localStorage`.
- When connecting, the server registers the device name (e.g., *"iPad Pro - Safari"*, *"Pixel 8 - Chrome"*) under **Settings → Devices**.
- Unclaimed devices are automatically bound to the authenticated user.

## Cross-Device Reading Progress
- As you read, the reader sends progress heartbeats (`page`, `totalPages`, `completed`) to `/api/v1/comics/:id/progress`.
- Progress is stored in the database per-user.
- When you open the same comic on another device, Comics Now! prompts you to resume from where you left off.

## The Downloads Queue
- Comics, series, or entire reading lists can be queued for offline reading via the **Download** button.
- The Downloads manager downloads pages in the background and stores them in browser **IndexedDB**.
- The download queue is persistent and resumes automatically if interrupted.

## Installing as an Offline PWA
Comics Now! is a full Progressive Web App:
- **On iOS / iPadOS**: Open the app in Safari, tap the **Share** button, and select **Add to Home Screen**.
- **On Android**: In Chrome, tap the menu and select **Install App** or **Add to Home screen**.
- **On Desktop (Chrome/Edge)**: Click the **Install** icon in the URL address bar.
- Once installed, downloaded comics can be read completely offline with zero internet access.
