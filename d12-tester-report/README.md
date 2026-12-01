# D12 — Can Someone Else Run Your App? Partner's table for PetPro OS

**App tested:** PetPro OS — https://github.com/tommypalmm/tommycapstone (commit `dbc807f`)
**Live URL:** https://tommycapstone-livid.vercel.app
**Tested:** 2026-12-01, fresh clone on a different computer (Linux, Node v22.23.5, git 2.43.0, Chromium). No keys were shared and none were needed.
**How:** I followed the README top to bottom and nothing else. I didn't ask the author anything, and nothing was fixed silently.

**Bottom line:** it runs from the README alone. Every step worked or had a workaround a stranger could find. Four things in the README didn't match what happened.

## Table

| Step | What the README said | What happened | How it got fixed |
|---|---|---|---|
| 1 · Install first | Node 22+, git, Chrome for one test | ✅ Node 22.23.5 and git 2.43.0 were fine. | — |
| 2 · Get the code | `git clone …`, `cd tommycapstone`, `npm install` | Cloned fine. `npm install` took ~10 s but printed **`1 critical severity vulnerability`**; `npm audit` points at `next` 16.0.0–16.4.4. It also changed `package-lock.json`, so the fresh clone shows a modified file right after install. | Didn't block anything, so I kept going. Not fixed. |
| 3 · Secrets: `.env.example` | "lists every variable name with `YOUR_KEY_HERE` as the value" | No `YOUR_KEY_HERE` anywhere in the file. It has `APP_URL=http://localhost:3000`, `CRON_SECRET=change-me`, and the other variables commented out with empty or example values. | Nothing needed locally. Not fixed: the README and the file disagree. |
| 3 · Secrets: copy it | `cp .env.example .env.local` | ✅ Worked. With that `.env.local`, plain `npm run dev` started and used the local database, and `/api/cron/tick` correctly returned 401 without the secret. | — |
| 3 · Secrets: Supabase | "each business's data is kept separate by account whic i thought was confusing but then understood" / "the supabase region has to use us east-2 instead of us-east 1" | Reads like a personal note, not an instruction. As a stranger I couldn't tell what I'm supposed to do or click. | Didn't need Supabase locally, so I skipped it. Not fixed. |
| 4 · Start it | `DATABASE_URL= APP_URL=http://localhost:3000 npm run dev`, open http://localhost:3000 | ✅ Home page loaded. `.data/` was created. | — |
| 4 · Try a booking: set hours | "sign up …, set your hours and add a service in Settings" | Signup worked. The hours already showed 9:00 AM – 5:00 PM, so I clicked **Save hours** and got a green "Hours and scheduling saved." But the yellow box still said **"Set your operating hours"** and no booking link appeared. The day checkboxes start unticked, and neither the README nor the page says to tick them. (`screenshots/6-after-save-hours.png`) | Figured it out by trial and error: ticked Mon–Sat and saved again. Then "Your booking page is live." and the link showed up. |
| 4 · Try a booking: add a service | "add a service in Settings" | ✅ Added "Full groom - small dog", 60 min, $65. | — |
| 4 · Try a booking: book it | "open your booking link in a private window" | ✅ Booked Thu Dec 3, 10:00 AM for "Biscuit" with text consent. Got a "You're booked!" page. The 10:00 slot then disappeared for the next visitor, and the booking showed on the owner's Today page under "Next 7 days". (`8-book.png`, `10-confirmed.png`) | — |
| 4 · Texts | "Texts don't actually send locally, they show up on the Texts page." | ✅ The confirmation text was on the Texts page, marked "simulated". (`11-texts.png`) | — |
| 4 · Start over | "Delete [`.data/`] if you want to start over." | ✅ Deleted it, restarted, and got a clean database with `.data/` recreated. | — |
| 5 · Run the tests | `npm test`: "about two minutes" | 2 min 13 s. **20 of 21 passed, 1 failed:** *S3 · Given a load/connection failure, when data can't be fetched, then an error state shows…* with `ENOTEMPTY: directory not empty, rmdir '/tmp/petpro-chrome-…/Default'`. | Re-ran just that test file twice and it passed 3/3 both times, so the failure is flaky (an error while cleaning up Chrome's temp folder). Not fixed. |
| Live URL | https://tommycapstone-livid.vercel.app | ✅ `/`, `/signup` and `/pricing` all load. | — |

## What didn't match the README (summary)
1. **Hours:** the days must be ticked, but the README and the page don't say so, and "Save hours" says "saved" with zero days ticked.
2. **`npm test`:** one test fails sometimes (Chrome temp-folder cleanup) and passes on re-run.
3. **`.env.example`:** doesn't use `YOUR_KEY_HERE` as the README says.
4. **Supabase section:** written as personal notes, not steps.
5. **`npm install`:** warns about a critical vulnerability in `next` and modifies `package-lock.json`.

## Screenshots
- `screenshots/6-after-save-hours.png`: "saved" message while "Set your operating hours" is still showing
- `screenshots/8-book.png`: public booking page
- `screenshots/10-confirmed.png`: client confirmation
- `screenshots/11-texts.png`: owner's Texts page with the simulated confirmation SMS
