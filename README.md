# SPORTSVISION — Match Analytics Engine

> **Sports is Data Disguised as Entertainment.**

A responsive React + Vite cricket analytics web application designed around one codebase for desktop, mobile browsers, PWA installation, and Android packaging through Capacitor.

## Features
- **Responsive Cricket Analytics Dashboard**: Live scoreboard, KPI cards (CRR, RRR, Projected Score, Boundaries), and Recharts run progression.
- **Live-Match Simulation**: Real-time ball-by-ball simulation toggle.
- **Batting & Bowling Analytics**: Full batting scorecard (R, B, 4s, 6s, SR) and bowling figures (O, R, W, Dots, Econ).
- **CSV Import & Export**: Load custom ball-by-ball datasets or export match reports.
- **AI-Style Win Probability & What-If Simulator**: Interactive sliders for target score, run-rate delta, and wickets lost.
- **Local Workspace Persistence**: Automatically saves match state in `localStorage`.
- **PWA & Capacitor Ready**: Includes `manifest.webmanifest` and `capacitor.config.json`.

## Run Locally
```bash
npm install
npm run dev
```

## Build & Test
```bash
npm test
npm run build
```

## Android (Capacitor)
```bash
npm run mobile:android
npm run mobile:open
```
