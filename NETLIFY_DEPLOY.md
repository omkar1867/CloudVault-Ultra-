# Deploy to Netlify

## Option A: GitHub (recommended, auto-deploys on every push)
```bash
git init && git add . && git commit -m "Nimbus: first version"
git branch -M main
git remote add origin https://github.com/<you>/nimbus.git
git push -u origin main
```
1. In Netlify choose *Add new site → Import an existing project* and connect the GitHub repo.
2. Build command: leave empty. Publish directory: `.` (already set in `netlify.toml`).
3. Click *Deploy*. Your site goes live at `https://<name>.netlify.app`.
4. Add that domain to Firebase *Authentication → Settings → Authorized domains*.

## Option B: Drag and drop
Zip the project folder contents (or drag the folder) onto https://app.netlify.com/drop, then do step 4 above.

## Custom domain
*Domain management → Add a domain*, then authorize it in Firebase too.
