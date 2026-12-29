# FrameLab website

Served by GitHub Pages at https://framelabbowling.com (custom domain in `CNAME`).
Moved from namrahkram.github.io/framelab on 2026-12-17; GitHub forwards the old addresses here.
Flier QR codes use /get/<center>/ and ?ct=<campaign>: never change those paths.

# FrameLab Coach invitations

- `.well-known/apple-app-site-association` tells iPhones and iPads that
  links under `/join/` belong to FrameLab Coach, so tapping one opens the
  app instead of this website.
- Invites look like `/join/<code>?r=s&n=Amy`: `<code>` is the iCloud
  share's code (from `https://www.icloud.com/share/<code>`), `r` the role
  (`f` Full Access, `s` Scorekeeper, `v` View Only), `n` who it's for.
- `/join/<code>` isn't a real page, so in a browser `404.html` sends it to
  `join/index.html` as `?k=<code>`. That page shows Open in FrameLab Coach
  and the install button. It also reads older invites (`?s=&role=&for=`).
- `INSTALL_URL` in `join/index.html` is where people without the app get
  it: the TestFlight public link for now, the App Store link later (change
  `INSTALL_LABEL` too). The app's `ProgramSharing.installURL` should match.

# FrameLab Coach home page

`coach/index.html` (styles in `coach/home.css`) is the Coach marketing page at
https://framelabbowling.com/coach/, built like the FrameLab home page: same dark teal
grid, Barlow Condensed and Inter.

## Screenshots

Every device on the page shows `coach/img/<name>.png` if that file exists,
and a dashed placeholder naming the file if it doesn't. Save these into
`coach/img/` with exactly these names (PNG, full resolution is fine):

| File | Device | Screen |
| --- | --- | --- |
| `scoring-ipad.png` | iPad, landscape | Scoring a Squad game: scoresheet and pin deck |
| `bakers-ipad.png` | iPad, landscape | A Baker game with the Bakers column |
| `championship-ipad.png` | iPad, landscape | The Championship Baker (Holiday Classic) |
| `practice-ipad.png` | iPad, landscape | A practice with its drills |
| `observations-ipad.png` | iPad, landscape | Coach Observations |
| `stats-mac.png` | Mac window | Stats, Team view (a window capture is shown on a desktop inside the laptop) |
| `home-iphone.png` | iPhone | Home with Up Next |
| `lineup-iphone.png` | iPhone | Start Game lineup, mid-drag |
| `results-iphone.png` | iPhone | Match Results peek with opponent bowler scores |
| `leaves-iphone.png` | iPhone | Leave detail with Impact to Score |
| `records-iphone.png` | iPhone | Program Records for a squad |
| `web-scoring.png`, `web-stats.png`, `web-home.png` | Browser, 1280 x 800 at 2x | The web app, from its practice version with the made-up season |
| `web-phone.png` | Phone, 390 x 844 at 3x | Scoring on the web app, same practice version |
| `card-match.png` | Share card, 4:5 Post | Match Recap |
| `card-player.png` | Share card, 4:5 Post | Player of the Match |
| `card-tournament.png` | Share card, 4:5 Post | Tournament Recap |
| `season-pdf.png` | Paper, 8.5 x 11 | A season summary PDF page |

Use demo bowlers, or get permission, before showing students' real names.

## Updates

The Updates section lists builds newest first. For each new build, add an
`<li>` at the top of the first `<ol class="timeline">`, move `class="latest"`
and the Latest tag to it, and move the oldest one into Earlier builds.
