# D12 — Partner's table for PetPro OS (tommycapstone)

**Tested:** 2026-12-01, fresh clone of commit `dbc807f` on a different computer (Linux, Node 22). README only, no keys, no help from the author.
**Result:** it runs. Every step worked, or had a workaround a stranger could find.

## Table

| Step | What the README said | What happened | How it got fixed |
|---|---|---|---|
| 2 · Get the code | `npm install` | Worked (~10 s), but warned **1 critical vulnerability** (`next` 16.0–16.4.4) and modified `package-lock.json`. | Didn't block anything, so I kept going. |
| 3 · Secrets | `.env.example` uses `YOUR_KEY_HERE` for every value | It doesn't use `YOUR_KEY_HERE` anywhere (`CRON_SECRET=change-me`, the rest commented out). | Nothing needed locally. `cp .env.example .env.local` + `npm run dev` still worked. |
| 3 · Supabase | "…kept separate by account whic i thought was confusing…" / "us east-2 instead of us-east 1" | Reads like personal notes. I couldn't tell what to do. | Skipped (not needed locally). |
| 4 · Start it | `DATABASE_URL= APP_URL=http://localhost:3000 npm run dev` | ✅ Loaded at localhost:3000. | — |
| 4 · Try a booking | "set your hours and add a service in Settings" | Hours were pre-filled 9–5, so I clicked **Save hours** and got "saved". But the booking page stayed off ("Set your operating hours"). The day checkboxes start unticked, and nothing says to tick them. | Trial and error: ticked the days and saved again. Then the booking link appeared. |
| 4 · Book + texts | Book in a private window; texts appear on the Texts page | ✅ Booked, the slot disappeared for others, the booking showed on the dashboard, and the simulated text was on the Texts page. | — |
| 5 · Tests | `npm test`, about 2 min | 2 min 13 s, **20/21 passed**. The S3 "load/connection failure" test failed with `ENOTEMPTY … petpro-chrome-…`. | Re-ran that file alone, and it passed 2/2. Flaky. |
| Live URL | https://tommycapstone-livid.vercel.app | ✅ All pages and links work; it's fine on mobile. | — |

## Other bugs found while using the app (not README problems)
1. **"Reschedule" cancels the booking immediately.** If the client then leaves without picking a new time, the appointment is gone. The new-time form is also empty, so they retype everything.
2. **The text-consent box is ignored for returning clients.** A second booking made with the box *unticked* still sent texts.
3. A returning client's name gets overwritten by whatever they typed last ("Casey Client" became "casey client").
4. **The owner can mark a future booking "completed".**
5. When the **owner** cancels, Alerts says "*client* cancelled". A client's **reschedule** is reported (and texted to the owner) as a cancellation.
6. Booking with a hand-edited time that's outside opening hours shows "that time was just taken by someone else" (the wrong message, but it's correctly blocked).
7. A service marked "Require a down payment" books with no down payment when no payment link is set, and the owner isn't warned.
8. The CSV export shows prices as `65.0000000000000000`.
9. Login has no lockout after repeated wrong passwords.

**Not tested:** the 24-hour reminder text firing on its own; I stopped the session before it was due.

**Worked well:** XSS blocked, double-booking blocked, the 24-hour/60-day limits enforced against URL tampering, C/STOP/START text replies, owner add/cancel, 404 pages, mobile layout.
