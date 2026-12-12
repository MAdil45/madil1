# Website design handoff · December 12, 2026

## Next session — Projects

Open `index.html#projects`. The current panel lists GeoS2Py and geospatial scene rendering. Start the next design session here, using publicly available project descriptions and assets. The website repository is [MAdil45/madil1](https://github.com/MAdil45/madil1).

## Research panel

Open `index.html#research` for the year timeline, publication and abstract filters, and inline article details. Use public research material.

Muhammad Adil’s [Google Scholar profile](https://scholar.google.com/citations?user=SyKq5A4AAAAJ&hl=en) is the source for citation counts. Use the all-time profile total and the cited-by value for each matching work. The snapshot lives in `design-concepts/research/records.js` alongside the research entries. A missing count displays a Scholar link.

The timeline runs from 2018 to the current year and opens on the latest year. The right-hand filter switches between all works, publications, and abstracts. Up to three cards are visible before the list scrolls. Selecting a work opens its details alongside the list on desktop and below it on narrow screens.

The current collection has 19 works. Each detail includes takeaways, keywords, source links, and an enlargable local graphic from `assets/research/`. Three graphics reproduce credited paper figures (Missisquoi Bay forecasts, the water-model framework, and Roman Urdu sentiment architecture). The other 16 are labeled original schematics. The December 12 Scholar snapshot records 57 total citations.

## Current design

- Home opens the short introduction. Four labeled controls follow the globe’s curve. About opens a rounded rectangular card with a soft green reflected edge.
- The About card contains a circular portrait, name centered over the candidate line, biography, four interest tags, and three degrees with university links. The two rows reveal once when About opens. Reduced-motion users see the content immediately.
- Profile sizing: the portrait scales from 96 to 176 CSS pixels at the default font size. The interests and education rows each have 32 pixels of space above them. The layers icon centers vertically against the entire interests row, including wrapped tags.
- The globe spins until interaction. Drag to explore and scroll or pinch for satellite detail. Clicking the right side resumes the current overview or pulls back from a close-up over the location being explored.

About rises from below while Research slides in from the right. The incoming panel and globe scale together over 1.55 seconds. The map canvas keeps a stable resolution during the transition. Reduced-motion visitors see the destination directly.

## Files and verification

- `index.html` holds the panel content, icons, navigation, and source links. `style.css` controls responsive layout and one-time reveals. `site.js` handles panel selection and browser history. `globe.js` handles map imagery, gestures, and rotation.
- `research.js` and `research.css` control the timeline and detail pane. All 19 graphics were checked in Chrome at desktop and phone widths.
- Open the HTML file directly for a local preview. Close-up imagery uses online tile services. Imagery acknowledgments are in `README.md`.
- Chrome checks passed at widths of 320, 390, 701, 820, 995, and 1440 pixels. Checks covered portrait sizing, both row gaps, icon centering within one pixel, timeline overflow, navigation, and reduced motion.
