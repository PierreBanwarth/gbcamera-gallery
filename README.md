# GB Camera Community Gallery

Static GitHub Pages site showing the photos published anonymously
from the GBCamera Android Manager app.

- API: `https://gbcam.pierrebanwarth.com/api/gallery/*` (community
  gallery module of the gbcamera-telemetry collector)
- No build step: a single `index.html`, no dependencies, no tracking.
- Two display modes (mosaic / insta-like feed) and two sorts
  (recent / top likes), persisted in localStorage.
- Likes are anonymous: a random client id is generated locally and
  sent as `X-Like-Client`; the server stores only a salted hash and
  one like per (photo, client).

## Test locally

Open `index.html` through any static server (or just the file — the
API allows all origins):

```
python -m http.server 8080
```

## Publish

Push to `main`; GitHub Pages serves the `main` branch root.
