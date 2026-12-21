# Kushagra & Dimple — Wedding Invitation Website

Files:
- `index.html` — the whole website (fonts, photo and designs are built in)
- `cover.jpg` — preview picture shown when the link is shared on WhatsApp
- `music.mp3` — ADD THIS YOURSELF (see below)

## Publish on GitHub Pages (free)
1. Sign in at github.com → **New repository** → name it e.g. `kush-dimple-wedding` → **Public** → create.
2. **Add file → Upload files** → drag in `index.html`, `cover.jpg` (and `music.mp3` when ready) → **Commit changes**.
3. **Settings → Pages** → "Deploy from a branch" → branch **main**, folder **/ (root)** → **Save**.
4. About a minute later your link appears, e.g. `https://YOUR-USERNAME.github.io/kush-dimple-wedding/`.

## Adding music
1. Rename your song file to exactly `music.mp3` (lower-case).
2. Upload it to the same repository next to `index.html`.
That's it: the music starts softly when a guest touches the seal and the doors open, and a small
music button appears at the top-right to pause or play it. Until `music.mp3` is uploaded, the button stays hidden.
Tip: keep the file under about 5 MB (a 2–4 minute song at 128 kbps) so it loads fast on mobile data.

## Optional: nicer WhatsApp link preview
In `index.html`, change `content="cover.jpg"` near the top to the full link,
e.g. `content="https://YOUR-USERNAME.github.io/kush-dimple-wedding/cover.jpg"`.
