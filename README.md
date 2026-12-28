# Taiwan 2027 Hub

![Taipei 101 skyline](https://commons.wikimedia.org/wiki/Special:FilePath/Taipei_101_2009_amk-Edit3.jpg?width=1280)

Personal Progressive Web App for planning a week-long, weekend-to-weekend trip to Taiwan in October 2027 out of the Texas Triangle. Built as a zero-dependency static site (`index.html`, `manifest.json`, `sw.js`) hosted on GitHub Pages and designed to run from an iPhone Home Screen.

## Features

- **Home:** Editable trip countdown, a $2,300 trip savings tracker with a one-tap biweekly transfer button and projected completion date, and an offline TWD/USD converter with an editable exchange rate.
- **Flights:** Quick-launch links for Google Flights (AUS, IAH, DFW, SAT, or all four at once) plus Kayak, Skyscanner, and Google Explore. Includes a fare log that tracks prices, airlines, notes, and saved links while pinning the lowest fare to the top.
- **Itinerary:** Day 1 through Day 9 planner plus an **Ideas (Any Day)** section and freeform brainstorm box for early planning before locking events into specific days.
- **Notes:** Unstructured **General** tab with an auto-saving freeform scratchpad, alongside categorized **Food**, **Transit**, and **Packing** lists.
- **Offline & Backups:** Everything saves automatically to `localStorage`, caches via a service worker for offline use, and supports JSON export, copy, file import, and paste restore from Settings.

## Project Structure

```text
.
├── index.html      # Full app (HTML, CSS, JS, and embedded icon)
├── manifest.json   # PWA manifest for standalone Home Screen launch
├── sw.js           # Network-first service worker for offline caching
└── README.md
```

## Setup

1. Enable **GitHub Pages** in repository **Settings > Pages** (Deploy from branch: `main`, folder: `/ (root)`).
2. Open the published URL in Safari on iPhone.
3. Tap **Share > Add to Home Screen**.

---

*Photo: Taipei 101 via Wikimedia Commons.*
