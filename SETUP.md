# AR Dashboard — Deploy Guide
### GitHub → Supabase → Vercel — Full Setup (~20 minutes)

---

## WHAT YOU'LL END UP WITH

- A URL like: https://ar-dashboard.vercel.app
- Everyone on the team opens it on their phone — no app, no login
- Any edit from any device updates instantly for everyone
- Zero monthly cost (all free tiers)

---

## STEP 1 — SUPABASE (your database)

**1.1  Create account**
→ Go to supabase.com
→ Click "Start your project" → Sign up with Google

**1.2  Create a new project**
→ Click "New Project"
→ Name it: ar-dashboard
→ Set a database password (save it somewhere)
→ Region: US East (or closest to you)
→ Click "Create New Project" — wait ~2 minutes

**1.3  Create the database table**
→ In the left sidebar click "SQL Editor"
→ Click "New Query"
→ Paste this ENTIRE block and click "Run":

```sql
create table ar_items (
  id             text primary key,
  category       text not null,
  store          text default '',
  location       text default '',
  status         text default 'Pending',
  assignee       text default 'Unassigned',
  notes          text default '',
  date           text default '',
  reminder       boolean default false,
  contract_amt   text default '',
  billed_amt     text default '',
  aging          text default 'Current',
  derrick_approved boolean default false,
  derrick_date   text default '',
  derrick_notes  text default '',
  created_at     timestamptz default now()
);

-- Allow anyone with the link to read and write (no login required)
alter table ar_items enable row level security;

create policy "Public read" on ar_items for select using (true);
create policy "Public insert" on ar_items for insert with check (true);
create policy "Public update" on ar_items for update using (true);
create policy "Public delete" on ar_items for delete using (true);

-- Enable real-time so all devices sync instantly
alter publication supabase_realtime add table ar_items;
```

**1.4  Get your API keys**
→ Left sidebar → "Project Settings" (gear icon) → "API"
→ Copy two things:
   - "Project URL"  (looks like: https://abcdefgh.supabase.co)
   - "anon public" key  (long string starting with eyJ...)
→ Save these — you'll need them in Step 3

---

## STEP 2 — GITHUB (stores your code)

**2.1  Create account**
→ Go to github.com → Sign up (free)

**2.2  Create a new repository**
→ Click the "+" in top right → "New repository"
→ Name: ar-dashboard
→ Set to Private (so your code isn't public)
→ Click "Create repository"

**2.3  Upload the project files**
→ On the new repo page, click "uploading an existing file"
→ Drag the entire ar-dashboard folder contents into the window:
   - package.json
   - vite.config.js
   - index.html
   - .gitignore
   - .env.example
   - src/ (folder — drag the whole folder)
→ Click "Commit changes"

---

## STEP 3 — VERCEL (hosts your app)

**3.1  Create account**
→ Go to vercel.com
→ Click "Sign Up" → "Continue with GitHub" (use the same GitHub account)

**3.2  Import your project**
→ Click "Add New" → "Project"
→ Find "ar-dashboard" in the list → click "Import"
→ Leave all settings as default — Vercel auto-detects Vite

**3.3  Add environment variables (your Supabase keys)**
→ Before clicking "Deploy", scroll down to "Environment Variables"
→ Add two variables:

   Name:  VITE_SUPABASE_URL
   Value: (paste your Supabase Project URL from Step 1.4)

   Name:  VITE_SUPABASE_ANON_KEY
   Value: (paste your Supabase anon key from Step 1.4)

→ Click "Deploy"
→ Wait ~1 minute

**3.4  Your app is live**
→ Vercel gives you a URL like: https://ar-dashboard-abc123.vercel.app
→ Open it on your phone — it works immediately
→ Send the link to your team

---

## STEP 4 — OPTIONAL: CUSTOM URL

If you want something cleaner like ar.yourcompany.com:
→ In Vercel → your project → "Settings" → "Domains"
→ Add your domain and follow their DNS instructions
→ Takes about 10 minutes

---

## HOW UPDATES WORK GOING FORWARD

Any time you want to update the app (new features, etc):
→ Go to github.com → your ar-dashboard repo
→ Edit the file directly in GitHub (click the file → pencil icon)
→ Commit the change
→ Vercel automatically detects the change and re-deploys in ~1 minute

No terminal. No code knowledge needed for simple edits.

---

## TROUBLESHOOTING

**"Error: Missing Supabase URL"**
→ You forgot to add environment variables in Vercel Step 3.3
→ Go to Vercel → Project → Settings → Environment Variables → add them → Redeploy

**App loads but no data shows**
→ You may have skipped the SQL step. Go back to Supabase SQL Editor and run the query again.

**Real-time not syncing between devices**
→ Make sure you ran the last line of the SQL: alter publication supabase_realtime add table ar_items;

---

## QUICK REFERENCE

| Service   | Purpose              | Cost  | URL               |
|-----------|----------------------|-------|-------------------|
| GitHub    | Stores your code     | Free  | github.com        |
| Supabase  | Database + real-time | Free  | supabase.com      |
| Vercel    | Hosts the app        | Free  | vercel.com        |
