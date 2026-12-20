# Kettle Hill Coffee Roasters: Responsive Landing Page

Task 01 for UpStartInterns. A one-page site that works on a phone and a laptop.

## How to run
No build step. Download or clone the repo and open `index.html` in a browser.
Optional: `python3 -m http.server` then visit http://localhost:8000

## What is included
- **Mobile layout (default):** single column; sections stack.
- **Desktop layout (768px and up):** two-column hero and a three-column bean grid, set in one `@media (min-width:768px)` block.
- **Real content:** a fictional Pune coffee roaster with beans, prices, an ordering process and a visit section.
- **Images that do not overflow:** `img { max-width:100%; height:auto }`. The image is an SVG embedded directly in `index.html`.

## Decisions
- **Mobile-first CSS:** the base styles are for phones, and the desktop rules only add to them.
- **No external libraries, fonts or images:** nothing to load, and the page works offline.
- **`box-sizing:border-box` and `overflow-wrap:break-word`:** so padding and long words cannot push the page wider than the screen.

## How I checked it
Opened in Chrome DevTools at 375px width and confirmed no horizontal scrollbar. Also checked at 768px and 1280px.
