# Update Dental Care — Live Website (Rajbari)

Live site for **Update Dental Care, Rajbari** — Dr. Riazul Islam (BDS, Rangpur Medical College), Oral and Dental Surgeon.

- Address: Panna Chattor, Nannu Tower, Rajbari Sadar, Rajbari
- Hours: 10:30 AM–2:00 PM
- Phones: 01742011251, 01861047459
- Facebook: https://www.facebook.com/profile.php?id=61575687780658
- Admin: Sajeeb Khan — sksajeebkhan003@gmail.com (password is set separately through a secure flow, never in this repo)

## What's in this version

`index.html` is the approved sketch, deployed as a single self-contained page:

- Header nav: Home, About, Services, Reviews, Book An Appointment (no Contact link in header)
- Hero: 4-image auto-sliding carousel
- Dynamic Services (click to show details + average Bangladesh prices in Taka, labelled average/starting, call to confirm)
- Before & After: close-up face/teeth of the same Bangladeshi woman (sample photos)
- Reviews: sample names/photos, labelled as samples until real ones are added
- Booking form: on submit shows the appointment message with a single **Send to Both on WhatsApp** action — Admin WhatsApp 01734103067 and Doctor WhatsApp 01742011251 (tap-to-send `wa.me` links with the message pre-filled; true automatic sending needs WhatsApp Business API setup)
- Admin panel (footer "Admin" link): login, dashboard, appointments, services editor, photos/reviews manager, clinic settings; Approve / Reject icons with popup, status turns to "Approved by Admin" / "Rejected by Admin" and syncs everywhere
- Smart Call button: mobile = phone call to 01742011251, computer = WhatsApp call
- Mobile responsive

## Supabase wiring (added 2026-11-29)

- **Project:** https://zkwpatqxpzknabtoqipc.supabase.co (Free, Tokyo). Tables `public.appointments`, `public.services` (6 rows), `public.reviews` exist, RLS on, anon can SELECT services/reviews/appointments and INSERT appointments. Verified via API: `GET /rest/v1/services` returns 200 with 6 rows, `GET /rest/v1/appointments` returns 200.
- **To connect the page, paste the publishable key in ONE place:** in `index.html`, find `window.UDC_SUPABASE` near the top of the scripts at the end of the file and replace `PASTE_YOUR_SUPABASE_PUBLISHABLE_KEY_HERE` with the publishable key (`sb_publishable_...`) from Supabase Settings → API Keys. No key is stored in this repo. NEVER put the secret key (`sb_secret_...`) in this file — Supabase blocks secret keys in browsers.
- **What is wired:** on page load the Services detail panel prices come from `public.services` (price_from + price_range, still labelled average/starting, call to confirm); if Supabase is unreachable the in-page average prices are used instead. Submitting the booking form INSERTs a row into `public.appointments` (patient_name, phone, treatment, preferred_date, preferred_time, message, status='pending') and shows "Saved in our system ✔" next to the WhatsApp message; the Send to Both on WhatsApp tap-to-send buttons are unchanged.
- **Admin login — REAL (Supabase Auth, added 2026-11-30):** the demo login (any password worked) is gone. Admin signs in at the footer Admin link with sksajeebkhan003@gmail.com and the password thomas set himself in Supabase Auth (user UID a00282bb-1d4a-4e57-9905-b7cd101ded08, confirmed 2026-11-30). The page POSTs to `/auth/v1/token?grant_type=password` with the apikey header, checks the returned user email is exactly sksajeebkhan003@gmail.com, and stores only the access token in sessionStorage (cleared when the tab closes; never localStorage, never in code). The password is never stored anywhere in this repo. Log out clears the session.
- **Admin Approve / Reject now saves in Supabase:** when logged in, every Supabase request sends `Authorization: Bearer <access token>` in addition to the apikey header, and Approve/Reject PATCHes `/rest/v1/appointments?id=eq.<uuid>` with status 'Approved by Admin' / 'Rejected by Admin'. The message then says "Saved in Supabase ✔" on success, or a clear error if it fails. RLS policies added 2026-11-30: authenticated users can UPDATE appointments/services/reviews, INSERT reviews and DELETE reviews. Anon can still only SELECT services/reviews/appointments and INSERT appointments — do NOT grant UPDATE to anon, or any visitor could approve/reject bookings.
- **Admin password:** set by thomas himself in Supabase Auth on 2026-11-30. It is not stored anywhere here, in the code, or in chat.
- **WhatsApp:** tap-to-send only in this version, not automatic sending.

## Current status (honest)

- **Hosting:** LIVE at https://update-dental-care.vercel.app/ — deployed 2026-11-30 00:27 by manual upload in the browser (Vercel Drop to the existing project update-dental-care, team Sajeeb Khan, Hobby). Vercel MCP deploys are still blocked 403 for team 'sajeeb-khan' (`authorize_team_access` does not exist in the Vercel tools), so redeploy via the browser, not via MCP. The publishable key is set as the Vercel environment variable SUPABASE_PUBLISHABLE_KEY (Production + Preview, added 2026-11-30 00:48); `vercel.json` substitutes it into the placeholder at build time, and the live page was verified to contain it. A test booking inserted via API returned 201 and was then deleted, leaving appointments at 0 rows.
- **Site files are deploy-ready:** `index.html` is now 130 KB (was 5.6 MB) with the 17 unique photos as files in `assets/` (42 image uses, deduplicated). Same content, same Supabase wiring, just smaller and faster. Deploy it as a static site, no build command, output = repository root.
- **Database:** Supabase is connected and wired as described above, once the publishable key is pasted in. Until then the page works exactly as before (in-page prices + WhatsApp only).

## Deploy

- Deploy via the browser (Vercel Drop) to the existing project update-dental-care — do NOT deploy via Vercel MCP, it returns 403 for team 'sajeeb-khan' and `authorize_team_access` does not exist. The zip for upload is `update-dental-care-live.zip` in the workspace (index.html + vercel.json + README.md + assets/). `vercel.json` has a buildCommand that substitutes the SUPABASE_PUBLISHABLE_KEY environment variable into the placeholder in index.html at build time; output = repository root. Make sure the SUPABASE_PUBLISHABLE_KEY env var is set (Production + Preview) before redeploying, or the page falls back to in-page prices and WhatsApp-only bookings.
