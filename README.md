# Personal Library — Telegram Mini App (v1.0)

Local-first personal PDF/EPUB library. Book files and metadata are stored in the user's browser storage (IndexedDB); the server does not store uploaded books.

## Features
- Telegram Mini App entry point and `/start` bot (long polling)
- Telegram `initData` signature validation endpoint
- Local IndexedDB storage for books and original PDF/EPUB files
- PDF.js PDF reader with page restore and progress tracking
- epub.js EPUB reader with CFI position restore and typography controls
- Book collection, statuses, search, sorting, manual paper-book records
- Reading stats, annual goal, streak/activity view
- ZIP backup/restore containing books, files, covers and metadata
- Responsive mobile-first UI

## Requirements
- Node.js 18+
- Public HTTPS URL for Telegram Mini Apps
- A bot token from @BotFather

## Run locally
```bash
npm install
cp .env.example .env
npm start
```
Open `http://localhost:3000` for browser preview. For local preview, Telegram auth and bot are optional.

## Connect Telegram
1. Create a bot with `@BotFather` and copy its token.
2. Copy `.env.example` to `.env` and set `BOT_TOKEN`, `BOT_USERNAME`, `APP_URL`, and optionally `PORT`.
3. Deploy this Node app to a host with HTTPS. Set `APP_URL` to the deployed HTTPS root URL.
4. In `@BotFather`, use `/mybots` → your bot → Bot Settings → Menu Button → Configure menu button. Set the Web App URL to the same `APP_URL` and choose a button title such as `Open library`.
5. Restart the server. Send `/start` to the bot; it will return an Open Library button.

The included bot uses long polling. Run a single server instance to avoid competing pollers. For production scale, move bot updates to a webhook and use a process manager.

## Storage and privacy notes
- PDF/EPUB files are stored in IndexedDB in the Telegram in-app browser context. They are not uploaded to this app's server.
- Browser/WebView storage can be cleared by the operating system, Telegram, or the user. Users should create ZIP backups regularly.
- Local browser storage is isolated per app origin and browser context. A separate browser or device will not automatically see the same library.
- Very large files may exceed available device quota. Import is capped at 150 MB per file in this MVP; the actual available quota depends on the device.
- PDF/EPUB parsing libraries and fonts load from CDNs in this first version, so first launch requires internet access.
- This is a working MVP, not a formally audited production release. Test on target Android and iOS Telegram clients before public launch.

## Project layout
- `server.js` — Express server, Telegram auth verification, `/start` bot polling
- `public/index.html` — app structure
- `public/styles.css` — visual system and responsive styling
- `public/app.js` — IndexedDB, library, readers, progress, backup/restore
- `public/sw.js` — app-shell cache
