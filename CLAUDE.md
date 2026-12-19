# Jacks Home Practice

At-home practice app for the Northumberland Jacks 11U baseball team. Kids log in, work through drill activities, and earn raffle entries. Coaches manage players, activities, questions and the raffle.

Started as a UBC MET ETEC 523 "DIY mobile project" exercise. It is a working prototype with real players in it, so treat the database as production.

## About the owner

- Ken is not a terminal user. Explain changes in plain language, and prefer GitHub web upload / web editor steps over git CLI instructions when he needs to do something himself.
- No em dashes in any text written for Ken or shown in the app.
- Hosting: GitHub Pages at https://kenpeterson2112.github.io/Jacks-academy/. A push to `main` (the default branch) runs `.github/workflows/deploy-pages.yml`, which publishes the top-level `*.html` files, the `media/` folder (images and GIFs for activities) and the archived Outfield IQ build. Do not move it to Netlify.

## Files

- `index.html`: the whole app. One file: React 18 + Babel standalone from CDN (versions pinned), supabase-js v2. No build step. Keep it single-file unless Ken asks otherwise.
- `ground-ball-drill.html`: standalone animated drill page (SVG + vanilla JS). Linked from activities, not embedded in the app.
- `supabase/schema.sql`: the original database setup (tables + RPC functions + grants). Reference copy; already applied.
- `supabase/2026-10-15-categories-and-new-drills.sql`: adds `activities.category` and `activities.image_url`, updates `_refresh_completion`, `player_home` and `coach_save_activity`, hides the 3 original activities (category 'Retired', unpublished), and loads the 15 Skills & Drills activities. Already applied; reference only. Ken later deleted the 3 retired activities himself, so only the 15 drills remain.
- `supabase/2026-10-16-drill-directions.sql`: full step-by-step directions for the 15 drills from the coach's "Skills & Drills" handout (summary and drill_steps), plus YouTube links for 10 of them and each drill's equipment. Already applied; reference only.
- `supabase/2026-10-23-hip-rotation-drills.sql`: adds two Hitting activities (Hip Rotation #1 and #2) with their YouTube videos and the coach's full directions, renumbering Fielding and Pitching sort order so Hitting stays grouped (17 activities total). Never applied and superseded by the Nov 6 sheet update; do not run it.
- `supabase/2026-11-06-equipment-requests.sql`: adds `questions.kind` ('question' or 'request'), returns it from `player_home` and `coach_dashboard`, and adds `player_request_equipment`. Already applied Nov 6, 2026; reference only.
- `supabase/2026-11-06-drill-sheet-update.sql`: brings 5 drills (Single Tee, both Normal Glove drills, Shoulder Hip Separation #1, Full Motion) in line with the coaches' revised sheet; Ken hides the rest himself. Also adds the sheet's Hip Rotation #1 (whose steps are the October #2 drill, so it uses the "Hip rotation #2" video) and Single Tee's video. Already applied; reference only.
- `supabase/2026-11-06-reset-data.sql`: adds `coach_reset(token, what)` for the Settings tab's Reset data options ('questions', 'draws', 'tickets', 'progress'). Already applied; reference only.
- `supabase/2026-11-06-set-raffle-total.sql`: adds `coach_set_entries` (coach sets a player's raffle total; the coach adjustment in `bonus_entries` can now be negative), the `_earned_entries` helper, and clamps `_entries` at 0. Already applied; reference only.
- `supabase/2026-11-07-month-1-sheet.sql`: the coaches' "Month 1" sheet, copied word for word at Ken's request (slips included): Hip Rotation #1 renamed #2 and 10 reps, Single Tee 25 swings, Shoulder–Hip Separation #1 renamed and 10 reps, new Fielding Barehand and Fielding With Glove (with videos), both Normal Glove drills hidden. Applied after the app learned `Part:` lines.
- `media/`: images and GIFs used by activities. Reference them from an activity as `media/<file>`. Also holds the site icons (`favicon-32.png`, `favicon-192.png`, `apple-touch-icon.png`): the Northumberland Jacks "NJ" logo, cut out of the winter development poster Ken shared (replace with an official logo file if one turns up).
- `archive/outfield-iq/`: the first version of this repo (Outfield IQ, React + Vite). Kept as is and still deployed at `/Jacks-academy/outfield-iq/`. Copy pieces out of it rather than editing it.

## Backend (Supabase)

- Project: "Jacks Home Practice", ref `ieivgzhdgjizwabdlixs`, region ca-central-1. Separate from the Jacks Dugout lineup app's projects.
- The publishable key in `index.html` is meant to be public. Never put a service-role key in the client.
- **Security model:** no Supabase Auth. All tables have RLS on with no policies, and `anon` has no table access at all. Everything goes through `SECURITY DEFINER` RPC functions that take a session token (`p_token uuid`). `player_login` / `coach_login` create rows in `sessions`. Player tokens can only touch that player's data; `coach_*` functions call `_require_coach` first. The Supabase advisor warnings about anon-executable SECURITY DEFINER functions are expected for this design.
- Any new function must check the token the same way, and must be added to the explicit `grant execute ... to anon` list. Helpers (prefixed `_`) stay ungranted.
- Player login: name (case-insensitive) + 4-digit PIN, bcrypt via pgcrypto. 5 wrong tries locks the player for 10 minutes.
- Coach login: one shared passphrase, bcrypt hash in `settings.coach_pass_hash`. Changed from the app's Settings tab. Never write the passphrase into code or docs.

## Product rules

- Every activity has a `category` (Hitting, Fielding, Pitching so far), shown as a coloured chip. Players see no grouping or collapsing, by choice; only the coach Activities tab groups by category.
- Activity checklist: Watch (only if `video_url` or `image_url`; an image/GIF shows above the video), Pass the quiz (only if quiz has questions, must get all right), Do the drill (always), Send your video (only if `video_requested`).
- Drill steps are one per line. Lines starting with `Equipment:` (one item each) fill the expandable "Equipment List" at the top of the activity. Lines starting with `Setup:` or `Look for:` show as tips (Setup above the numbered steps, Look for below). A `Part:` line (e.g. `Part: Standing`) starts a section: a small green subheading, with step numbers starting again at 1. Every other line is a numbered step.
- Player navigation is kept simple for ages 9 to 11: the top bar always shows their raffle tickets (a small yellow pill, top right); inside an activity it also shows a big Back button (Log out only on the home screen), the bottom has Next (their next unfinished activity) and All activities, and the phone's back button returns to the list (browser history).
- Welcome slides (players only, `Welcome` and `WELCOME` in `index.html`): 4 slides (Your activities, Doing a drill, Equipment and questions, Win prizes) under "Welcome to the Jacks Academy!", each with the text on top and, below it, a small non-clickable mock of the real screen built from the app's own components, shown as an "Example": shrunk inside a phone-shaped frame and slightly faded, so nobody mistakes it for the real app. Opens by itself on a player's first login on a device (localStorage `jhp_welcome_seen:<name>`, so siblings on one phone each see it once) and from the round ? button in the player top bar. Coaches don't get it. Copy is Ken's, tightened for ages 9 to 11.
- Finished activities (player home) and answered questions (coach Questions tab) move into a collapsed section at the bottom. Collapsed by default; the open state is not remembered. The equipment list opens as a floating box that closes on a tap elsewhere.
- Equipment requests: the floating "Equipment List" box has a Request equipment button. Requests are stored in `questions` with `kind = 'request'` and answered with the same `coach_reply`. The coach Questions tab lists open Equipment requests above open Questions, with the player's name in large type; answered ones of both kinds share the collapsed Answered section.
- Coach layout: the section pills (Players, Progress, ...) are a second row inside the sticky dark top bar, so they never drift under it; on phones the row swipes sideways and the title shortens to "Coach". Switching section scrolls to the top. `html{scrollbar-gutter:stable}` keeps the page from shifting sideways when a short tab has no scrollbar.
- Coach Activities tab: visible activities are grouped under headings by category (Hitting, Fielding, Pitching, then any others), and hidden ones sit in a "Hidden from players" group at the bottom (in category order). Each card has a "Hide from players" checkbox after Edit (saves `published` through `coach_save_activity` with the full activity). The editor's Category is a dropdown of existing categories plus "+ New category...", which shows a text box.
- Settings tab has a Reset data card: questions and equipment requests, past raffle draws, raffle tickets (same as a new round), and activity progress. Each asks for a second tap and warns it cannot be undone (the free Supabase plan has no restorable backups). Players, PINs and activities are never reset.
- Kids send videos to the coach on WhatsApp. The app only stores a checkbox ("I sent my video"). Do not add video uploads without asking: it involves storing video of minors.
- Completion is computed server-side in `_refresh_completion` and is permanent once earned (unchecking a box later does not remove it).
- Raffle: 1 entry per completed activity, 2 if it requested a video, plus a coach adjustment (`bonus_entries`, may be negative; the total never goes below 0). On the Players tab, Manage, the coach types or steps the player's total raffle tickets and saves; the app works out the adjustment. Only completions since the current round started count. `coach_new_round` resets the round and bonuses. Draws are weighted by entries.
- Prizes: no preset list. The coach types the prize into the box on the Raffle tab for each draw.
- Quiz answers are graded in the database; the client never receives the correct answers.

## Design

Branding follows the Northumberland Jacks x Be On Time Athletics winter development poster: near-black `#0f1a13` (header, dark buttons), Jacks green `#16703d` (main buttons, header stripe), BOT yellow `#f2cf1d` (raffle ticket count, in-progress rings, draw winner), on a maple-bat tan page `#ecdfc3` with cream cards `#fbf8f0` (no bright white backgrounds anywhere; use `var(--card)`). Soft tan `#ebe3cf` for tips, lines `#dccdab`. Red `#c0392b` is only for wrong answers, alerts and remove buttons. Colours are CSS variables in `:root` at the top of `index.html`. Headings in Graduate (Google Fonts), body in Nunito. Mobile-first: most players use a parent's phone.

## Known limits / ideas

- Videos must be YouTube links. Images/GIFs can be any image URL, or `media/<file>` for a file committed to this repo.
- The drills have no quiz questions yet.
- Database changes that delete rows have been blocked from Claude's Supabase connection; prefer hiding (`published = false`) over deleting, or give Ken SQL to run in the Supabase SQL Editor.
- No per-coach accounts; all coaches share one passphrase.
- Free tier Supabase pauses after a week of no activity. `.github/workflows/keep-supabase-awake.yml` pings the database every day (`player_login` with a name too long to exist, so it answers BAD_LOGIN and writes nothing) and retries for about 5 minutes, which also wakes a project that just went to sleep. It used to ping every 3 days, but from late November 2026 the project went to sleep between pings. A red run means it did not answer after the retries, likely paused. Ken's free plan allows only 2 active projects, so restoring one can mean pausing another. GitHub turns off scheduled workflows after 60 days with no commits to the repo; re-enable it from the Actions tab if that happens.
