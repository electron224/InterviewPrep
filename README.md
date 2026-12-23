# Interview Prep — SDE-2 India 6-Week Sprint

A single-file study tracker for SDE-2 interviews in India, focused on DSA, Low-Level Design (LLD), and High-Level Design (HLD). Built for 2–3 hours a day over six weeks.

**Live app:** https://electron224.github.io/InterviewPrep/

![Dashboard](assets/dashboard.png)

![DSA problem tracker](assets/dsa.png)

## What is included

- **6-week roadmap** — 44 weekly tasks covering DSA topics, LLD designs, HLD systems, revision, and mock interviews.
- **DSA tracker** — 86 curated problems across 12 patterns with difficulty tags, pattern hints, search, and filters.
- **LLD tracker** — 12 designs with discussion checklists and per-problem notes.
- **HLD tracker** — 13 systems with key discussion points and per-problem notes.
- **Dashboard** — overall and per-track progress, target-date countdown, 25/50 minute focus timer, daily routine, and a "Next up" queue.
- **Resources** — curated DSA, LLD, HLD, and India-specific SDE-2 preparation links.

## How to use

1. Open the live app on a laptop, ideally in the browser you use for study.
2. Pick a target date in the dashboard.
3. Follow the weekly roadmap and check off problems and tasks as you complete them.
4. Add short notes to LLD and HLD designs — key classes, components, and tradeoffs.
5. In week 6, stop adding new topics and focus on revision, mock interviews, and applications.

## Local setup

No build step. Open `index.html` directly in a browser:

```sh
open index.html
```

Or serve it locally:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Progress storage

All progress, notes, and the target date are saved in the browser's `localStorage` under the key `interviewprep-v1`. There is no account or backend.

- Progress persists across restarts in the same browser profile and URL.
- Progress does not sync across browsers, devices, or different origins (`file://` vs the GitHub Pages URL).
- Clearing site data, using incognito, or pressing **Reset** removes saved progress.

## Project structure

```
index.html        # entire app: styles, data, and logic
assets/           # README screenshots
```
