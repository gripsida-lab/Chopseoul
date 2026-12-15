# Chop — Seoul Local Food Guide (Junggu)

A single-page food guide to eight locally-loved restaurants and eateries in Jung-gu, Seoul —
Myeongdong, Euljiro, Namdaemun and Sindang — made for travelers.

Each spot has a photo, a short read on why locals go, English/Japanese menu notes, a summary of
Korean-language reviews, and one-tap links to Google, Kakao and Naver maps.

Live: https://gripsida-lab.github.io/Chopseoul/

## What's here

- `index.html` — the whole app: markup, styles, data and scripts in one file (no build step).
- `photos/` — one photo per restaurant, named by the place's `id`.

## Notes

- Everything is static: no backend, no external JS. `localStorage` keeps a visitor's saved places.
- Image paths are relative (`./photos/...`) so the page also works from a subpath such as
  `https://<user>.github.io/chop/`.
- Fonts: Barlow Condensed and JetBrains Mono load from Google Fonts, with a system-sans fallback.
- Analytics: Google Analytics 4 (`G-JBK0YCM78V`) with `place_view`, `map_click` and `language_switch` events.
