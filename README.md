# GB Camera Community Gallery

Static GitHub Pages site showing the photos published from the
GBCamera Android Manager app (voluntary pseudo, no accounts).

- API: `https://gbcam.pierrebanwarth.com/api/gallery/*` (community
  gallery module of the gbcamera-telemetry collector)
- No build step: a single `index.html`, no dependencies, no tracking.
- Two display modes (mosaic / insta-like feed), persisted in
  localStorage. A single chronological feed: photos in publication
  order, newest first (no sort tabs, no featured section).
- Photo detail view: big pixelated image, title, @pseudo, date,
  palette, theme tag, passive like count (when > 0), and minimal
  share actions (copy link, native share) using the collector's
  per-photo share page
  `https://gbcam.pierrebanwarth.com/gallery/photo/<id>`.
- Shareable anchors: every photo has `#p-<id>`; opening a detail
  updates the URL, and a hash on load opens and scrolls to the photo.
- FR/EN toggle (persisted; default follows the browser language).
- Likes are anonymous and happen in the app: it sends its install id
  as the like client, so app likes survive reinstall. The gallery
  only displays the count (passively, in the detail view); it no
  longer sends likes itself.
- Open Graph + Twitter card meta with a static `og.png` banner
  (1200x630, DMG green).

## Test locally

Open `index.html` through any static server (or just the file — the
API allows all origins):

```
python -m http.server 8080
```

## Publish

Push to `main`; GitHub Pages serves the `main` branch root.
