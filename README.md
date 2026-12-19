# Amir’s Desk

A calm, responsive personal dashboard built with plain HTML, CSS, and JavaScript.

## Features
- Live clock and date
- Daily tasks with dated activity history
- Daily notes with automatic local saving and note history
- Seven-day habit tracker with weekday labels and dated check-in history
- All-time activity log with date grouping, filters, and search
- Adjustable Pomodoro focus and break timers with an optional sound alarm
- Daily progress, dark/light theme, and responsive layout

## Run locally
Serve the folder so both pages share browser storage:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000/`.

## Publish with GitHub Pages
Keep both `index.html` and `history.html` in the repository root. In **Settings → Pages**, choose **Deploy from a branch**, select branch **main** and folder **/(root)**, then save. The site appears at:

https://farmanara.github.io/first-dashboard/

Activity is stored in the visitor’s browser using localStorage and is not synced between devices.
