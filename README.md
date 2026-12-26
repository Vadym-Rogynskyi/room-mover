# Room Mover

Arrange real-size furniture on a floor plan before you lift anything, with walkway and door-swing checks.

**Live site:** https://vadym-rogynskyi.github.io/room-mover/

![Screenshot of Room Mover](cover.jpg)

## What it does

- Drag, turn and resize 18 true-to-scale pieces
- Red warnings for overlaps, blocked doors and tight walkways
- Adjustable room size, doors and windows
- Snap to walls and a tape measure tool
- Imperial or metric, saved in your browser

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
