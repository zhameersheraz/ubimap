# UbiMap, agent brief

Paste everything from here down into an agent that has the repository open. It gives
the agent the project, the current state, the rules that do not change, the commands,
and the traps in this machine.

---

## 0. In one paragraph

UbiMap is a phone-first web app that tells a Filipino farmer whether a field suits ube
(purple yam), what to plant in rotation, and when to plant it, using NASA Earth
observation data. It was built for the 2026 NASA Space Apps Challenge, challenge *Field
Shift: Adapting Farms with NASA Data*, for the Pagadian City local event. The hackathon
ran 14 to 15 November 2026. **The project was never submitted to NASA, on purpose.** It is
now Zhameer Sheraz Tampugao's personal project and the work continues as such.

## 1. Where everything is

| What | Where |
|---|---|
| Repository | `C:\Users\ASUS\OneDrive\Documents\MiniMax\HACKATHON\NASA-HACKATHON\UbiMap` |
| GitHub | `https://github.com/zhameersheraz/ubimap` (public, branch `main`) |
| Live app | `https://ubimap.pages.dev` |
| Live deck | `https://ubimap.pages.dev/ubimap-deck.pdf` (7 slides, English) |
| GitHub Pages mirror | `https://zhameersheraz.github.io/ubimap/` |
| Parent folder with the docs | `...\NASA-HACKATHON\` holds `CLAUDE.md`, `GUIDE.md`, `research_notes\` |
| Head commit at the time of writing | `b9b4482` |

The working tree is clean, `main` matches `origin/main`, and the live site is that
commit. Cloudflare Pages serves the app, and a GitHub Action mirrors it to GitHub Pages.

## 2. What is true right now

* The app is built, tested, live and verified. It opens on a hero with the NASA MODIS
  plate, then three steps: pick the field, set the farm profile, read the result.
* It speaks **Bisaya, Filipino and English. English is the default.** The switcher is
  top right, the theme toggle is the round button beside it.
* The light theme is the default. The night print dark theme is one tap away on the round
  button beside the language switcher. The choice remembers itself in `localStorage` under
  `ubimap-theme`.
* The hosted demo is the **7 slide deck**, not a video. A video was built once, rejected
  by the owner, and deleted from git, from `public/`, from the disk and from the site.
  Do not rebuild it.
* The old video URLs now **301 to the deck**. That is deliberate, see trap 4.
* The NASA project page was never filled in and never submitted. See section 4.

## 3. What you are here to do

Continue the project as the owner's personal piece of work. In practice:

1. Keep it working. Build, audit, engine test, deploy, verify.
2. Add or change features without breaking the three languages, the design language, the
   numbers or the audit.
3. Keep the copy honest. The whole point of this project is that it does not overclaim.

If the owner gives you a specific task, do that task and do not go re-planning the
project, re-branding it, or "improving" things he did not ask about.

## 4. The hard no-go list

* **Do not submit to NASA.** Do not log in to `spaceappschallenge.org`, do not open the
  project page, do not submit anything. The owner decided this. `SUBMISSION.md` stays in
  the repository as parked material, ready if he ever wants it.
* **Do not send anything to another person.** No email, no invite, no form submit, no
  message, no notification to anyone. The owner sends every one of those himself.
* **Do not edit `scripts/audit_claims.py`.** It is the gate. 55 checks, read only.
* **Do not rebuild the demo video.**
* **Do not rebrand.** Do not remove the NASA mentions, do not remove or change the team
  credits in the app, the README, the deck or `SUBMISSION.md`. The owner was explicit:
  the project reads as it reads.
* **Do not use an em dash** in any copy, any file, any commit message. Plain hyphen or a
  full stop. The audit checks the markdown for em dashes.
* **Do not invent a number.** If a value is missing, show it as missing. Never estimate,
  never round a figure into a claim, never show a ground sensor reading that was not
  measured.

## 5. The rules that never change

* **Three languages.** English default, Bisaya and Filipino one tap away. The copy in
  `src/i18n/strings.js` is written to the same order in all three blocks. A new string
  needs three entries.
* **The Bisaya rule.** If a word is not certain, do not use it. Where Bisaya or Filipino
  has no word, use the English word instead of inventing one. Mixing English into
  Bisaya is fine and normal here, the interface already does it for technical terms like
  *rotation*, *Tilt* and *Live*. The owner checks every Bisaya word and rejects anything
  that looks made up or Tagalog.
* **Every threshold carries its source.** `src/data/agronomy.json` holds each agronomic
  threshold with a source and a `verified` flag. A threshold marked `verified: false` is
  a team working value, not a fact.
* **The NASA POWER API sends no CORS headers**, so a browser cannot call it directly.
  Live calls go through the proxy in `server/server.mjs` and through
  `functions/api/power/[[path]].js` in the deployed build.
* **Do not use Google Earth Engine.** It needs an approved Cloud Project and OAuth, and a
  model nobody can re-run is not a model a farmer can be shown.
* **NASA does not endorse this project** and every dataset has its own citation terms.
  The Sources panel carries the citations.

## 6. The commands

Run from the repository root.

```bash
# build
npx vite build

# local preview, serves dist and proxies NASA POWER
node server/server.mjs 8080 dist          # then open http://localhost:8080

# the two gates, both must stay green
python scripts/audit_claims.py             # expect: ALL 55 CHECKS PASSED
npx vite build --ssr scripts/test_engine.mjs --outDir .tmp-test
node .tmp-test/test_engine.js              # expect: ALL CHECKS PASSED

# deck, after any UI change
node scripts/check_deck_overflow.mjs       # expect: no slide overflows
python scripts/build_deck.py               # writes deck/ubimap-deck.pdf and stages public/ubimap-deck.pdf

# screenshots, they drive the app with headless Chrome over CDP, no npm install needed
node scripts/shoot_screenshots.mjs http://localhost:8080 deck/shots
node scripts/shoot_readme_images.mjs http://localhost:8080 docs/images
node scripts/shoot_theme.mjs http://localhost:8080 out.png dark 1440 860

# deploy, git push does NOT rebuild Cloudflare, there is no webhook on the repo
git add -A && git commit -m "..." && git push origin main
curl.exe -s -X POST "https://api.cloudflare.com/client/v4/pages/webhooks/deploy_hooks/436b13e0-f381-443c-97fe-43f18d988b52"
# the build takes about 95 seconds, then verify the live bundle matches the local one
```

## 7. The traps in this environment

1. **The edit tool has corrupted non-ASCII Bisaya before.** Patch Bisaya text through
   `.tmp-patch/apply.mjs` with a JSON patch file, then run
   `node .tmp-patch/scan_bisaya.mjs` and grep for the replacement character. The patch
   script matches exactly one occurrence and retries the other line ending, so the patch
   text must be byte exact.
2. **PowerShell `rm` is an alias for `Remove-Item`, and `Remove-Item` is blocked.**
   Recoverable deletes go through
   `C:\Users\ASUS\.minimax\bin\mavis-trash.cmd -- "<target>"`. It moves files fine but
   fails on directories on this OneDrive path, so trash the files inside one by one.
3. **`npx vite build --ssr ... --outDir .tmp-test` wipes `.tmp-test`.** Keep scratch
   tooling in `.tmp-patch/` or `.tmp-shots/`, both are gitignored.
4. **A Cloudflare Pages asset cannot be purged.** The account has no zone, the Pages
   dashboard has no CDN purge control, and the API only exposes `purge_build_cache`. A
   file deleted from a deployment keeps serving from the edge for up to seven days. The
   fix that works is a rule in `public/_redirects`, because Pages applies redirects even
   when a cached asset exists at that path. Both old video URLs are handled that way.
5. **`git push` does not rebuild the Cloudflare site.** Push, then fire the deploy hook,
   then wait about 95 seconds, then compare the live bundle file name with the local one.
6. **Cloudflare Pages caches static assets for seven days.** Anything that changes
   content at the same path can stay stale. The app's own assets are hashed or
   revalidated, which is why they do not.
7. **The MapLibre attribution "i" is drawn in CSS** as a dot and a bar with `::before`
   and `::after`, not as a text glyph and not as the default background SVG. Put no text
   in it. Its focus ring is the app accent, not the browser blue.
8. **The deck and the README images are generated from live screenshots.** After any UI
   change, recapture and rebuild, or the deck carries a stale screenshot.
9. **`cd` inside a compound command can fail silently on this shell.** Use absolute paths
   and `git -C "<absolute path>"`.
10. **The screenshot scripts click `.btn-demo`** to pick the demo field. If the hero
    changes, that class has to survive.

## 8. The design language

The interface was rebuilt in December 2026 to a seed label. Keep it. `DESIGN.md` is the
full reference, `PRODUCT.md` holds the audience and the product truth.

* **Ground.** Chalk stock `#F5F5F2` with paper cards `#FFFDF8` and near black ink
  `#18141C`. Never cream, never glass, never blur. The hero sits on a faint ruled line.
* **One accent at a time.** Ube violet `#5B2A86` for the header band, primary buttons,
  active chips and the highlighted word in the headline. Leaf green `#3E7C3A` carries
  positive data and the two stamped marks (the status stamp and the round plate seal).
  Amber `#C9861A` and clay `#B5482E` are bars and markers; amber text uses `#8A5A10`.
* **Night print.** The dark theme is the same label read under a lamp: ground `#141019`,
  surface `#1E1826`, ink `#F4F0E6`, violet `#8A55C8`, leaf `#6FA35A`.
* **Type.** Barlow Condensed for display, headings, numerals, buttons and chips (uppercase,
  tight leading). Barlow for body. Chivo Mono for micro labels, dataset tags, coordinates
  and table headers. All three are self hosted from `src/fonts/`, no runtime font request.
* **The hero.** A condensed headline with one word in violet, the sub copy, the green
  status stamp next to the actions, a mono stat rail read from the data at runtime, and
  the NASA MODIS plate framed as a printed label with its caption strip and green seal.
* **The rail numbers are read from the data at runtime**, never typed in: the cell count
  from the grid metadata, the layer count from the layer config, the climate years from
  the metadata span. A missing value shows a dash.
* **Motion is restrained.** No orbit, no glow pulse. Only short transitions and the
  reduced motion guard. Do not reintroduce the orbital console look.
* **Do not add glass blur to text, do not add a second accent, and do not put a
  gradient on a whole card.** Those are the things that make a dashboard look generated.
* The Impeccable detector stays clean: `npx impeccable detect dist/`. Its design system
  drift advisories are off in `.impeccable/config.json` because the bundle includes
  MapLibre's stylesheet and a print stylesheet; the anti-pattern rules stay on.

## 9. Where the truth lives

| Question | File |
|---|---|
| The idea, the corrected import premise, the model, the conventions | `CLAUDE.md` |
| The original handover, the science, the numbers | `GUIDE.md` |
| Ube agronomy with sources, PSA statistics, the validation protocol | `research_notes/UBE_AGRONOMY_AND_PH_DATA.md` |
| Judging criteria, the eight submission fields, the demo limits, 45 competitors | `research_notes/JUDGING_AND_COMPETITORS.md` |
| Every NASA endpoint tested from the Philippines | `research_notes/NASA_DATA_ACCESS.md` |
| The high resolution precipitation work | `research_notes/HIGH_RES_PRECIP_REPORT.md` |
| The NASA submission copy, parked but complete | `UbiMap/SUBMISSION.md` |
| The demo script and the deck layout | `UbiMap/DEMO_MATERIALS.md` |
| Every agronomic threshold with its source and verified flag | `UbiMap/src/data/agronomy.json` |
| The eleven GIBS layers | `UbiMap/src/data/nasaLayers.json` |
| The 300 cell grid and its metadata | `UbiMap/data/pilot_grid.json` |
| The PSA validation output | `UbiMap/data/validation_results.json` |
| The raw PSA figures | `psa_VOLUME_MT.json`, `psa_AREA_HA.json` |
| The 55 checks that guard every number in the copy | `UbiMap/scripts/audit_claims.py` |

## 10. The first ten minutes

1. `git -C "<repo>" status` and `git log --oneline -3`. The tree should be clean.
2. Read `CLAUDE.md` and `GUIDE.md` before touching the science or the copy.
3. `npx vite build`, then `node server/server.mjs 8080 dist`, then open
   `http://localhost:8080` and walk the three steps.
4. `python scripts/audit_claims.py`. If it is not 55 out of 55, something is wrong before
   you start.
5. Make one small change. Keep the three languages, keep the design language, keep the
   numbers honest.
6. Rebuild, recapture the screenshots, rebuild the deck if the UI moved.
7. Commit small, push, fire the deploy hook, wait, verify the live bundle and that the
   console is clean.

## 11. The team

Zhameer Sheraz Tampugao, the owner. Mark John Riel Alforque, Team Owner. Cathy Untolan
and Jerenze Levi Omandam, team members. The team is credited in the app, the README and
the submission copy, and that does not change.
