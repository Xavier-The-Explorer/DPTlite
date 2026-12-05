# Deploying DPTlite on Render (Step 1)

1. Put the project on GitHub (the folder that contains app.py, render.yaml, requirements.txt).
2. Render dashboard -> New -> Blueprint -> pick the repo -> Apply. Render reads render.yaml.
3. Wait for the build. Open https://<your-service>.onrender.com/healthz  -> it should say: ok
4. Register an account on the live site and run an analysis.

Free-tier facts (from Render's docs): the service sleeps after 15 minutes without traffic and takes about a minute to wake; the disk is
erased on every restart, redeploy and spin-down. With SQLite (this step) that means accounts, history and bookmarks disappear then. Step
2 moves them to PostgreSQL. Note: a FREE Render Postgres expires 30 days after creation (14 days grace, then it is deleted, no backups).

Run locally exactly as before:  python3 app.py   (no environment variables needed).
