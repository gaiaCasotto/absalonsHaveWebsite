# Absalons Have website (first draft)

A full-screen page with a 3D toad sitting on the ground. The horizon is a
quarter of the way up from the bottom of the screen. Tap the toad and it
hops to another spot on the ground.

The site is one page with several views, chosen by the address:

- home (no `#`): the title, the menu and the year links.
- `#2027` ("Next Edition"), `#2026` ("Previous Edition") and `#2025` (the first
  year, "Previous Edition" on the 2026 page) share the 3D scene with home. Changing between them slides the ground sideways and leaves the toad
  behind, then the toad hops in after you: from the left when you go forward
  in time, from the right when you go back. On a phone the screen is too
  narrow for a side, so it lands in the middle.
- `#2025` and `#2026` also have that year's poster (with the line-up), the
  volunteers who helped, and pictures.
  They scroll in a window between the year heading and the line where the
  plane below meets the ground: they rise from the ground and fade out at the top, while the heading, the dates and the play
  button scroll up and fade away. On phones the pictures come one after another. The pictures are placed as
  arranged in the Figma frames "2025 — photos (desktop 1440)" and "2026 —
  photos (desktop 1440)" (each picture's place is set on it in `index.html`).
  The poster, the volunteers and the pictures stand on an upright plane
  halfway back on the ground: when the toad is nearer than it, the toad is
  in front of them; further back, behind them.
- "Absalons Have" is the big title on home and a small link back home in
  the top left corner of every other page. Changing page makes it fly
  between the two, so you can see where it went.
- `#info` and `#krolle-bolle` are plain dark: the night scene fades out
  behind them. Info has the About text and the frequently asked
  questions. Each answer goes in its `<div class="info-body">` in
  `index.html`.

The play button, in the top right corner of every page, turns into the
spinning logo when clicked and back again. It plays the festival track,
`assets/absalons-have.mp3`, over and over until it is pressed again, also
while you move between pages. The track is only downloaded on the first
press. (It is `material/absalon hjemmeside med frø.mp3`, with the 5 s of
silence at the end cut so the loop runs on, re-encoded from 320 to
160 kbps, 9.9 MB, to save bandwidth.)

## Run it

The browser will not load the 3D model straight from a file, so serve the
folder locally:

    cd ~/AbsalonsHave/site
    python3 serve.py

Then open http://localhost:8000. (`serve.py` is Python's built-in server,
but it stops the browser from keeping old copies of the files, so a normal
reload shows your latest changes.) To try it on a phone or iPad on the same
Wi-Fi, run `python3 serve.py 8000 0.0.0.0` and open
`http://<this Mac's IP address>:8000` on the phone.

## Files

- `index.html`, `style.css`, `main.js`: the page.
- `serve.py`: the local server described above.
- `robots.txt`, `sitemap.xml`: point search engines to the site. The
  festival's dates and ticket link for Google are also in the `<head>` of
  `index.html`; update them with each new edition.
- `vendor/three/`: three.js 0.160.0 (MIT, see its `LICENSE`), the 3D
  library for the toad scene. Kept in the site rather than loaded from
  another server, so the site depends on nothing outside it.
- `assets/toad.glb`: the Fowler's toad scan, reduced from 1.4 million to
  about 30,000 faces with a 2048 px texture (2.8 MB). The scanning plate
  under the toad was removed and the toad faces +Z.
- `assets/2025/`, `assets/2026/`: the poster and pictures for each year page.
- `assets/logo-toad.png`: the logo, for the Info page and the play buttons.
- `assets/ground-strip.png`: the speckled ground at the bottom of the Info page.
- `fonts/BoecklinsUniverse.woff2`: Boecklins Universe by Peter Wiegel,
  SIL Open Font License (`fonts/BoecklinsUniverse-OFL.txt`).
- `fonts/Inter-Regular.woff2`: Inter by The Inter Project Authors, SIL Open
  Font License (`fonts/Inter-OFL.txt`), for the answers on the Info page.
- Both fonts are cut down to Latin letters, including æ, ø and å.

## Still to do

- The hop is a placeholder made in code: the whole toad moves in an arc
  without moving its legs. It is to be replaced by a hop animated in Blender.
