# Still Scroll

A calm, Instagram-style scroll feed — but instead of ads and envy, every card is a moment of mindfulness, gratitude, or gentle humor.

**Live app:** https://benjamin22-314.github.io/insta-insight/

## Features

- **~130 original pieces of content** across five kinds: impermanence insights ("there's a last time for everything"), gratitude prompts, classic mindfulness quotes, gentle humor, and 60-second micro-practices
- **Full-screen snap-scroll feed** (reels-style), reshuffled every session so it's different each time — plus a Shuffle button
- **Generative art** — every card gets a unique, deterministic SVG scene (suns, moons, waves, mountains, stars) so the same card always looks the same
- **Heart what lands** — tap the heart or double-tap the card (with the big-heart pop). Hearted items live in their own tab, newest first, with undo on removal
- **Interactive breathing cards** tucked into the feed (calm 4–6, box breathing, 4·7·8) with an animated guide circle
- **Share** any card via the native share sheet (clipboard fallback)
- **Installable PWA** — "Add to phone" button (native prompt on Android/desktop, step-by-step Share → Add to Home Screen sheet on iOS)
- Works fully **offline** after first load

## Tech notes

- **Zero-dependency PWA**: a single `index.html` with inline CSS/JS — no build step, no frameworks, no CDNs or external fonts
- All paths are **relative** (`./…`) so it works from the GitHub Pages subpath
- **Service worker** (`sw.js`): precaches the app shell, cache-first with background refresh, versioned cache name (`stillscroll-v1`) — **bump the version on every change** so installed phones pick up updates
- **Storage**: hearts are stored in IndexedDB, on-device only; `navigator.storage.persist()` is requested on boot. No accounts, no sync, no backend — data is per-device and lost if the app is removed
- **Icons**: 192/512 PNG + 180 apple-touch-icon, generated with a PowerShell System.Drawing script; the 512 icon is also declared `maskable`
- Mobile-first: safe-area insets, big touch targets, scroll-snap feed, no horizontal scroll
