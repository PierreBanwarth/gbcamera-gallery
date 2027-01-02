# GB Camera Community Gallery

Static GitHub Pages site showing the posts published from the
GBCamera Android Manager app (voluntary pseudo, no accounts).

- API: `https://gbcam.pierrebanwarth.com/api/gallery/*` (community
  gallery module of the gbcamera-telemetry collector)
- No build step: a single `index.html`, no dependencies, no tracking.
- Posts feed (gallery API v2): a post is 1 to 6 media items (GB
  photos and/or pixel-art videos) with shared fields (title, pseudo,
  theme, palette per item). The page fetches
  `GET /api/gallery/posts` (paged, newest first, up to 30 per page).
  If that endpoint answers 404 (server not yet updated), it falls
  back to the legacy `GET /api/gallery/photos` and renders each photo
  as a single-item post, so the site keeps working at all times.
- Two display modes (mosaic / insta-like feed), persisted in
  localStorage. Feed cards show all of a post's media in order;
  mosaic shows the first media with a "+N" badge on multi-media
  posts. Videos render as muted, non-playing thumbnails with a play
  badge (no poster exists); the detail view gives them full
  controls.
- Post detail view: all media, title, @pseudo, date, palette, theme
  tag, passive like count (when > 0), and minimal share actions
  (copy link, native share) pointing at the collector's per-post
  share page `https://gbcam.pierrebanwarth.com/gallery/post/<id>`
  (the legacy `/gallery/photo/<id>` share page is used while running
  on the fallback feed).
- Shareable anchors: every post has `#post-<id>`; opening a detail
  updates the URL, and a hash on load opens and scrolls to the post.
  Legacy `#p-<photo_id>` anchors (old shared links) resolve to the
  wrapped post via the post id or any item id when the feed exposes
  it, and the URL is then normalized to the post anchor.
- FR/EN toggle (persisted; default follows the browser language).
- Likes are anonymous and happen in the app: it sends its install id
  as the like client, so app likes survive reinstall. The gallery
  only displays the count (passively, in the detail view); it does
  not send likes itself.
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
