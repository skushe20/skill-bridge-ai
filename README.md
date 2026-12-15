# SkillBridge AI — full-stack starter

This is a deployable React + Vite + Supabase application based on the SkillBridge AI concept in your project PDF.

## Features included
- Supabase email/password signup and login.
- Student profile storage (course, year, target role, skills).
- Student / recruiter / institution account roles.
- Opportunity catalogue with external searches on LinkedIn, Naukri, Internshala, Indeed, Foundit and Instahyre.
- Save jobs and track applications through Saved → Applied → Assessment → Interview → Offer (also Rejected / Withdrawn).
- Interview date/time and notes fields.
- 15-question software fundamentals bank: 5 Easy, 5 Medium, 5 Hard, with explanations and saved scores.
- Skill-gap comparison against a sample role.
- Recruitment scam warning-keyword checker.
- Recruiter opportunity posting (role-gated by database policy).

## Important truth about integrations
The sample opportunity cards are clearly demo data. External platform buttons open role searches on those platforms; the app does not scrape or claim to have live access to private job-platform databases. Live listings require official partner APIs, permission, or a compliant feed. The scam checker is an explainable keyword-based first-pass tool, not a definitive AI fraud verdict. A real AI classifier needs a secured server-side API integration.

## 1. Create Supabase backend
1. Create a project at https://supabase.com/ (use an adult/guardian's help if account age rules require it).
2. Open **SQL Editor** and run all of `supabase/schema.sql`.
3. Open **Project Settings → API** and copy the Project URL and anon/public key.
4. Copy `.env.example` to `.env` and fill in:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
5. In Supabase Authentication settings, configure the allowed redirect URLs for your local and deployed app. For an initial demo, email confirmation may be disabled in Supabase Auth settings; otherwise users must verify email.

## 2. Run locally
Install Node.js (LTS), then in this folder run:
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## 3. Publish on the web
1. Push this folder to a private GitHub repository.
2. Create a project on https://vercel.com/ and import the repository.
3. Set build command `npm run build`, output directory `dist`.
4. Add the two environment variables from `.env` in Vercel Project Settings.
5. Deploy. Add the final Vercel URL to Supabase Auth redirect URLs.
6. Share the public Vercel URL with your project teammates/friends.

## Role setup
During signup choose Student, Recruiter, or Institution. Supabase policies allow users to edit their own profile; recruiters can publish opportunities after their role is set to recruiter. Institution analytics are a dashboard placeholder until institution reporting requirements and access controls are finalized.

## Before a public launch
- Add institution approval / recruiter verification and admin moderation.
- Add privacy policy, terms, consent and account deletion flow.
- Do not collect Aadhaar, PAN, OTPs, passwords for other sites, or unnecessary sensitive data.
- Replace sample data with approved feeds / verified employer submissions.
- Add server-side AI provider integration only through a protected backend function; never expose secret API keys in Vite client variables.
- Test role access, RLS policies, mobile layout and email verification before sharing widely.

## Project reference
Design Thinking Project (26CS111), SIH Problem ID 26044. Visual direction follows the provided three-page SkillBridge AI Claude PDF.
