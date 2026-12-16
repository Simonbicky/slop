# Echoes ceremony music

Static site for Echoes (Natasha and Simon), a duo playing bespoke wedding ceremony music.

Live: https://echoes-ceremony-music.vercel.app (song picker at `/songs.html`)

## Layout

| File | What it is |
| --- | --- |
| `index.html` | Landing page (all CSS/JS inline, wordmark image embedded) |
| `songs.html` | Song picker |
| `*.mp3` | Audio samples for the on-page player |
| `*-poster.jpg`, `duo-photo.jpg` | Images |
| `cant-help.mp4`, `here-i-am.mp4` | Live performance clips (see below) |

## Run locally

No build step. Serve the folder with any static server:

```sh
cd echoes
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploying

Deployed on Vercel as a plain static site from this folder (no framework, no build command, output directory `.`).

## Notes

- Fonts load from Google Fonts, so the page needs network access to render as designed.
- The two `.mp4` clips are large (about 10 MB and 5 MB). If they are not in this folder, copy them from the deployed site or the published artifact before running locally; the page works without them but the video players will be empty.
