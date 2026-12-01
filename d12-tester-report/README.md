# D12 — Can Someone Else Run Your App? Partner's table for PetPro OS

**App tested:** PetPro OS — https://github.com/tommypalmm/tommycapstone (commit `dbc807f`)
**Live URL:** https://tommycapstone-livid.vercel.app
**Tested:** 2026-12-01, fresh clone on a different computer (Linux, Node v22.23.5, git 2.43.0, Chromium). No keys were shared and none were needed.
**Rule followed:** the README and nothing else, no questions to the author, nothing fixed silently. See the note at the bottom about three places where I looked past the README.

## Table: every step that didn't work as written

| Step | What the README said | What happened | How it got fixed |
|---|---|---|---|
| 2 · Get the code (`npm install`) | `npm install` | Installed in ~10 s, but printed **`1 critical severity vulnerability`** (`next` 16.0.0–16.4.4; `npm audit` lists RCE advisories). It also changed `package-lock.json` (removed `"peer": true` lines), so a fresh clone is "dirty" right after install. | Not fixed. It didn't block running the app. Suggest running `npm audit fix` (upgrades `next`) and committing the lock file. |
| 3 · Secrets | "`.env.example` lists every variable name with `YOUR_KEY_HERE` as the value." | The file has **no** `YOUR_KEY_HERE` values. It has `APP_URL=http://localhost:3000`, `CRON_SECRET=change-me`, and the rest commented out. The assignment specifically asks for `YOUR_KEY_HERE`. | Not needed locally (no secrets required). Fix `.env.example` so it matches the README and the assignment. |
| 3 · Secrets (Supabase notes) | "each business's data is kept separate by account whic i thought was confusing but then understood" / "the supabase region has to use us east-2 instead of us-east 1" | These read as personal notes, not instructions. I couldn't tell what I'd be supposed to *do* if I were setting up Supabase. | Not needed locally. Rewrite as steps, e.g. "Create the Supabase project in region **us-east-2**." |
| 4 · Start it | `DATABASE_URL= APP_URL=http://localhost:3000 npm run dev`, open http://localhost:3000 | ✅ Worked. The home page loaded and `.data/` was created. | — |
| 4 · Try a booking: "set your hours … in Settings" | "sign up …, set your hours and add a service in Settings, then open your booking link" | The hours already showed 9:00 AM – 5:00 PM, so I clicked **Save hours** and got a green "Hours and scheduling saved." But the yellow box still said **"Set your operating hours"** and there was **no booking link**. The day checkboxes start unticked, and nothing told me so. (screenshot `6-after-save-hours.png`) | Figured it out myself: ticked the day checkboxes (Mon–Sat) and saved again. Then "Your booking page is live." and the link appeared. Suggest: README says "tick the days you're open", and/or the app ticks Mon–Fri by default or errors when no day is ticked. |
| 4 · Try a booking (rest) | "open your booking link in a private window. Texts … show up on the Texts page." | ✅ Booked "Full groom" for Thu Dec 3, 10:00 AM. Got the confirmation page, and the slot disappeared for the next visitor. It showed on the owner's dashboard and on the Texts page as a simulated SMS. | — |
| 5 · Run the tests | `npm test`: "about two minutes" | 2 min 13 s. **20 of 21 pass, 1 fails:** *S3 · Given a load/connection failure…* with `ENOTEMPTY: directory not empty, rmdir '/tmp/petpro-chrome-…/Default'`. | Re-ran `tests/s3-owner-dashboard.test.mjs` alone twice and it passed 3/3 both times, so it's **flaky**: it fails while cleaning up Chrome's temp folder, not on the app's behaviour. Not fixed. |
| 1 · Install first (Chrome) | "Google Chrome, only for one of the tests. Without it, that test is skipped." | It used the Chromium on this machine, which happened to be at `/usr/bin/google-chrome`. On Windows, or with Chrome installed somewhere else, it may skip even though Chrome is installed. | Nothing to fix on this machine. See the note below. |
| Live URL | https://tommycapstone-livid.vercel.app | ✅ `/`, `/signup` and `/pricing` all load. | — |

## Where I went past "README only" (so you know what's evidence vs. diagnosis)
I peeked at code in three places, **after** each problem had already happened. I did this only to give you a useful fix, not to get unstuck:
- `src/components/HoursFields.tsx`: the day checkboxes are `defaultChecked` only when that day already has saved hours, so on a new account they're all off.
- `tests/helpers/app.mjs:285`: the flaky failure is `rmSync` on the Chrome profile folder while Chrome's child processes are still writing. A `try/catch`, or closing the browser properly first, would fix it.
- `tests/helpers/app.mjs:234`: Chrome is only looked for at the macOS app path and `/usr/bin/google-chrome`, or wherever a `CHROME` environment variable points. The README doesn't mention `CHROME`.

## What your laptop was doing that the README didn't say (my guess, for your "question to answer")
- Your account already had hours saved, so you never saw unticked checkboxes on a fresh account.
- Your Mac has Chrome at the standard `/Applications/...` path, which the test looks for.
- Your npm version writes `"peer": true` to the lock file and the tester's didn't.

## Screenshots
- `screenshots/6-after-save-hours.png`: "saved" message while "Set your operating hours" is still showing
- `screenshots/8-book.png`: public booking page
- `screenshots/10-confirmed.png`: client confirmation
- `screenshots/11-texts.png`: owner's Texts page with the simulated confirmation SMS
