# 📱 Mobile Hang Fixer

A browser-based mobile app simulator that detects phone hang conditions in real time and fixes them instantly with one button click — **no reboot required**.

## Features

- 🔴 Real-time CPU, RAM, Temperature & Thread monitoring
- ⚠️ Automatic hang detection with animated warning banner
- ⚡ **"Fix Hang Now"** button — kills leaked processes, releases memory, flushes threads
- 📋 Live event log with timestamps
- 🟢 Instant system restore confirmation

## How to Run

Just open `index.html` in any browser — no build tools or dependencies needed.

```bash
git clone https://github.com/YOUR_USERNAME/mobile-hang-fixer.git
cd mobile-hang-fixer
open index.html
```

## Live Demo (GitHub Pages)

After enabling GitHub Pages, your app will be live at:
`https://YOUR_USERNAME.github.io/mobile-hang-fixer`

## How It Works

1. Click **Simulate hang** — watch metrics spike and critical processes appear
2. Warning banner triggers automatically when hang threshold is crossed
3. Click **Fix Hang Now** — the app kills zombie processes, releases cached memory, and flushes the thread pool
4. System is restored to normal in under 1 second

## Tech Stack

- Pure HTML, CSS, JavaScript — zero dependencies
- Tabler Icons (CDN)
