# Deploying DPTlite on Render (Step 1)

1. Put the project on GitHub (the folder that contains app.py, render.yaml, requirements.txt).
2. Render dashboard -> New -> Blueprint -> pick the repo -> Apply. Render reads render.yaml.
3. Wait for the build. Open https://<your-service>.onrender.com/healthz  -> it should say: ok
4. Register an account on the live site and run an analysis.

Free-tier facts (from Render's docs): the service sleeps after 15 minutes without traffic and takes about a minute to wake; the disk is
erased on every restart, redeploy and spin-down. With SQLite (this step) that means accounts, history and bookmarks disappear then. Step
2 moves them to PostgreSQL. Note: a FREE Render Postgres expires 30 days after creation (14 days grace, then it is deleted, no backups).

Run locally exactly as before:  python3 app.py   (no environment variables needed).


# Deploying DPTlite on Render with a permanent database (Step 2)

## A. Create the free database (Neon)
1. Sign up at neon.com (no credit card) -> create a project (any name, pick a region near Render's).
2. On the project dashboard click **Connect** and copy the connection string. It looks like
   `postgresql://user:password@ep-xxxx.region.aws.neon.tech/neondb?sslmode=require`
   Treat it like a password: never put it in GitHub.

## B. Test it on your own computer first (recommended, 2 minutes)
    pip install -r requirements.txt
    export DATABASE_URL='<the string from Neon>'      (Windows PowerShell:  $env:DATABASE_URL='...')
    python3 app.py
Register, analyze, save a bookmark, stop the app, start it again: your data is still there.
Without DATABASE_URL the app uses the local SQLite file exactly as before.

## C. Connect Render to it
1. Render dashboard -> your dptlite service -> **Environment** -> Add Environment Variable
   - Key: `DATABASE_URL`   Value: the Neon string  -> Save (Render redeploys).
2. Open the **Logs** tab. A healthy start shows gunicorn booting with no errors. If you see
   "DATABASE_URL is not set" the variable is missing; if you see a connection error, re-copy the string.
3. On the live site: register -> analyze -> save a bookmark -> Render **Manual Deploy** -> log in again.
   Your account and bookmark should still be there.

## Notes
- Neon's free plan (per Neon's docs): no expiry, 1 GB, pauses compute after 5 minutes idle and wakes
  in a few hundred milliseconds. Running past the monthly free compute allowance is what takes it offline.
- Supabase's free plan pauses a project after about a week of low activity (you must resume it by
  hand), which is why Neon fits a public demo better.
- Your old local dptlite.db data is NOT copied to the new database; the live site starts empty.
