# Train Station — Race & Training Hub

A transit-inspired race training dashboard and workout logger built as lightweight, single-file HTML apps backed by **Supabase** (Auth + PostgreSQL).

---

## Features

* **Main Training Hub (`index.html`)**
  * **Sign-In Gate:** Authenticated access via Supabase Auth.
  * **Hero & Split-Flap Arrival Board:** Live countdown (`T-DDD HHH MMM`) to the runner's next target race, entry status stamp, and bib badge.
  * **4-Card Bento Telemetry:** Goal Time, Build Volume (with progress bar), Longest Run, and Projected Finish / Current Focus.
  * **Recent Training Log:** Displays logged workouts with distance, pace, workout type, and notes.
  * **Race Timetable & Benchmarks:** Tracks upcoming and completed races with distance bullets (`5K`, `10K`, `13.1`, `26.2`) and status pills (`Registered`, `Waiting for Lottery`, `Training`, `Completed`).
  * **Arrival / Departure Follow Board:** Search/follow friends, send daily cheers (with compact green badge), and launch their live **Fundraising Links**.
  * **9:16 Story Card Generator:** Creates downloadable PNG transit cards for sharing training progress on social media.
* **Run & Race Logger (`trackrun.html`)**
  * **+ Log Run:** Log workouts in `mi` or `km` with optional pace and notes; automatically recalculates profile totals.
  * **Races & Goals:** Add/delete races, track bib numbers inline, and toggle an optional **General Training Goal** section.
  * **Fundraising Links:** Add/remove charity or foundation URLs (auto-prepends `https://` if omitted), synced directly to Supabase.
  * **Preview Demo Mode (Offline):** Built-in offline mode to preview and test all 3 tabs without needing a live login session.

---

## Project Structure

Keep all HTML files in the same root folder so relative links between `index.html` and `trackrun.html` continue to work.

| File | Purpose |
| :--- | :--- |
| `index.html` | Main training hub, sign-in gate, Arrival Board, Race Timetable, Follow Board, and Story Card modal. |
| `trackrun.html` | Dedicated logger portal for workouts, races/goals, bib numbers, and fundraising links. |
| `supabase_schema.sql` | Idempotent PostgreSQL schema, Row-Level Security (RLS) policies, and initial seed data. |
| `beta_testing_requirements.md` | Private beta scope, tester checklist, and feedback rubric. |
| `vscode_workflow_guide.md` | Day-to-day VS Code edit, preview, commit, and push workflow. |

---

## Tech Stack

* **Frontend:** Vanilla HTML/CSS/JavaScript + [Tailwind CSS](https://tailwindcss.com/) (CDN) + Google Fonts (`Inter`)
* **Backend:** [Supabase](https://supabase.com/) (`@supabase/supabase-js@2`) for Authentication, PostgreSQL database, and Row-Level Security (RLS)

---

## Getting Started (Local Preview)

1. **Clone the repository** and open the folder in **VS Code**.
2. Install the **Live Server** extension (recommended).
3. Right-click **`index.html`** and select **Open with Live Server**.
4. To test **`trackrun.html`** without signing in, open it directly and click **Preview Demo Mode (Offline)**.

---

## Supabase Setup

1. Create a project in the [Supabase Dashboard](https://supabase.com/dashboard).
2. Open **SQL Editor**, paste the contents of **`supabase_schema.sql`**, and click **Run**.
   * Creates `profiles`, `workouts`, `races`, `subscribers`, and `fundraisers` tables with RLS enabled.
   * Safe to re-run (uses `IF NOT EXISTS` and `DROP POLICY IF EXISTS`).
3. Under **Authentication → Users**, create user accounts (check **Auto Confirm User** for private beta testers).
4. In **`index.html`** and **`trackrun.html`**, confirm these two constants match your project:
   * `SUPABASE_URL`
   * `SUPABASE_ANON_KEY` (use only the public/anon publishable key — **never** commit a `service_role` or `sb_secret_` key to frontend code).

---

## Access & Admin Notes

* Standard runner accounts are scoped via **Row-Level Security (RLS)** so users can only view and edit their own `profiles`, `workouts`, `races`, and `fundraisers` rows.
* Admin/operator emails (configured via `isAdminOperatorEmail()` in the frontend and `public.is_admin()` in SQL) can view the **Station Directory** and switch between runner personas.

---

## Contributing Workflow

1. Edit `index.html` or `trackrun.html` in VS Code and save (`Cmd+S` / `Ctrl+S`).
2. Preview locally with **Live Server** and check the browser console for errors.
3. Review your diff in **Source Control** before committing.
4. Commit with a short, descriptive message and **Sync Changes** to push to GitHub.