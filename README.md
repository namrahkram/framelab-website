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

The page shows only the web app, coach.framelabbowling.com. Phones show
`coach/img/<name>.png` if that file exists, and a dashed placeholder naming
the file if it doesn't. All of these come from the web app's practice version
with the made-up Lakeview Lancers season:

| File | Size | Screen |
| --- | --- | --- |
| `web-scoring`, `web-baker`, `web-championship`, `web-practice` | Browser, 1280 x 800 at 2x | One for each game type button |
| `web-home`, `web-stats` (dark), `web-bowler`, `web-observations` | Browser, 1280 x 800 at 2x | Home, team stats, one bowler, Coach Observations |
| `web-phone`, `web-phone-home`, `web-phone-lineup`, `web-phone-results`, `web-phone-leave`, `web-phone-records` | Phone, 390 x 844 at 3x | Scoring, Home, Order and lanes, a match, the 10 pin, program records |
| `web-card-match`, `web-card-player`, `web-card-tournament` | 1080 x 1350 | Recap cards |
| `web-summary` | Letter page | A season summary |
| `og-web` | 1200 x 630 | The picture shown when the link is shared |

`coach/support/`, `coach/privacy/` and `join/` still serve people testing the
iPhone, iPad and Mac app, so keep them even though this page doesn't link there.

Use demo bowlers, or get permission, before showing students' real names.

## Updates

The Updates section lists changes newest first. For each update, add an
`<li>` at the top of `<ol class="timeline">` and move `class="latest"` and the
tag to it.
