# D12 — Can Someone Else Run It? Tester report

**Project tested:** PetPro OS — https://github.com/tommypalmm/tommycapstone (commit `dbc807f`)
**Live URL:** https://tommycapstone-livid.vercel.app
**Tested on:** 2026-12-01, a fresh Linux machine (Node v22.23.5, git 2.43.0, headless Chromium). I had no prior setup and no accounts or keys.
**Method:** I followed the README step by step exactly as written and wrote down every place I got stuck, guessed, or found something different from what the README said.

## Verdict

**Yes, someone else can run it.** Every README step worked with no help from the author and no secrets. A booking went all the way through, client to owner. The test suite ran and passed 20 of 21 tests on the first run. The one failure is a flaky cleanup step, not an app bug (details below). The README has a few small inaccuracies and one setup gotcha worth fixing.

## Step by step

| README step | Result | Notes |
|---|---|---|
| 1. Install first (Node 22+, git, Chrome) | ✅ | Node 22.23.5 worked fine. |
| 2. `git clone` + `npm install` | ✅ (~10 s) | Prints `1 critical severity vulnerability` (in `next`, see issue 4). Also rewrites `package-lock.json` slightly (`"peer": true` lines removed, from a different npm version). Harmless. |
| 3. Secrets | ✅ | None needed locally, as the README says. |
| 4. `DATABASE_URL= APP_URL=http://localhost:3000 npm run dev` | ✅ | Home page loaded at http://localhost:3000. `.data/` was created as described. |
| 4. Try a booking (signup → hours + service → booking link in private window) | ✅ after one stumble | See issue 1. After that, the booking was confirmed, the slot vanished for other clients, the owner dashboard showed the appointment, and the simulated confirmation text appeared on the Texts page, all as the README says. |
| 5. `npm test` | ⚠️ 20/21 pass (2 min 13 s) | Matches the "about two minutes" claim. 1 failure, see issue 2. It passed 2 of 2 times when I re-ran that file alone. |
| Live URL | ✅ | `/`, `/signup` and `/pricing` all return 200. |
| Docs links (PRD, decisions 0004, test plan) | ✅ | All the files exist. |

## Issues found (most important first)

1. **Setup gotcha: the operating-hours checkboxes start unticked, and "Save hours" says it saved anyway.**
   The time fields are pre-filled with 9:00 AM – 5:00 PM, so it looks like the hours are already set. I clicked **Save hours** and got a green "Hours and scheduling saved." But the yellow box still said "Set your operating hours" and the booking link stayed hidden. I only got past it by ticking the day checkboxes. (Screenshot: `screenshots/6-after-save-hours.png`.)
   *Suggestion:* tick Mon–Fri by default, or show an error when no days are ticked. Also add "tick the days you're open" to README step 4.

2. **`npm test` can fail with `ENOTEMPTY ... rmdir '/tmp/petpro-chrome-…/Default'`** in *S3 · Given a load/connection failure…* (`tests/helpers/app.mjs:285`).
   This is a race in cleanup: Chrome's child processes are still writing to the profile folder when the test deletes it. The test's assertions themselves passed. It's flaky: the whole run failed once, and re-running that file alone passed 2 of 2 times.
   *Suggestion:* wrap the `rmSync` in `try/catch`, or wait for the browser to close (`Browser.close` over the DevTools connection) before deleting.

3. **The README says `.env.example` uses `YOUR_KEY_HERE` as the value. It doesn't.** The real file has `CRON_SECRET=change-me`, commented-out keys, and so on. Minor, but a reader who checks will be confused.

4. **`npm audit` reports a critical vulnerability in `next` 16.0.0–16.4.4** (including unauthenticated RCE advisories), and `npm audit fix` is available. Worth upgrading before the live site takes real users.

5. **Small README notes**
   - The README says the Chrome test is skipped without Chrome, but the test only looks in two places: the macOS app path and `/usr/bin/google-chrome`. On Windows, or with Chromium installed elsewhere, it's skipped even when a browser is installed. You can set the `CHROME` environment variable to point at one, but the README doesn't mention it.
   - `package.json` has no `"engines": { "node": ">=22" }` field, so a user on an older Node gets no warning.
   - The Supabase notes ("which i thought was confusing but then understood", "us east-2 instead of us-east 1") read as personal notes. Rewrite them as instructions, e.g. "Create the Supabase project in **us-east-2**."
   - The "Repo layout" section doesn't mention `CLAUDE.md`, which is in the repo.
   - "Still to come: automatic CI checks." That's fine, just noting it.

## What worked well
- Being able to run with no accounts at all (built-in database, simulated texts) is excellent, and the hardest part of these assignments to get right.
- The **Careful** warning about `DATABASE_URL` pointing at production is exactly the right thing to call out.
- The tests use a separate throwaway database and are mapped to acceptance criteria in `docs/test-plan.md`.
- The booking UX is clear: the 24-hour minimum notice was respected, a booked slot disappeared for the next client, and the SMS consent wording was explicit.

## Screenshots
- `screenshots/6-after-save-hours.png`: "saved" message alongside the unresolved "Set your operating hours" warning (issue 1)
- `screenshots/8-book.png`: public booking page
- `screenshots/10-confirmed.png`: client confirmation
- `screenshots/11-texts.png`: owner's Texts page with the simulated confirmation SMS
