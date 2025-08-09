
# IG Widget – Vercel Flat (Ready to Import)

This bundle is flat (index.html at the project root) so Vercel can serve it without a build step. It includes a serverless API at `/api/posts` that reads your Notion database.

## Files
- `index.html` — Instagram-like 3-column grid widget with compact refresh button and drag-reorder
- `api/posts.js` — Notion → JSON endpoint, supports Image as URL or Files & media
- `package.json` — Notion SDK
- `vercel.json` — Basic Vercel config (static + serverless)

## Deploy (GitHub → Vercel)
1. Create a new GitHub repo and upload all files **exactly as-is** (index.html must be at the repo root).
2. In Vercel → Add New → Project → import that repo.
3. When prompted, set:
   - Framework Preset: **Other**
   - Build Command: **(leave empty)**
   - Output Directory: **(leave empty)**
4. Under **Settings → Environment Variables**, add:
   - `NOTION_TOKEN` — your Notion internal integration secret
   - `NOTION_DATABASE_ID` — e.g. `24a4bed5c20b80b1ad85fa0924d4f384`
   - Optional: `USERNAME`, `PROFILE_URL`, `AVATAR_URL`
5. Click **Deploy**.

## Notion Setup
- Database properties (exact names):
  - **Name** (Title)
  - **Image** (URL or Files & media)
  - **Link** (URL)
  - **Order** (Number)
  - **Published** (Checkbox)
- Share the DB with your integration: open DB → ••• (top right) → **Add connections** → pick your integration.

## Test
- Open `https://YOUR-APP.vercel.app/api/posts` — you should see JSON with `posts`.
- Open `https://YOUR-APP.vercel.app` — widget grid should render.
- In Notion, `/embed` the site URL. Use the small refresh icon to fetch updates.

## Notes
- Notion file URLs can expire. Prefer public external image URLs when possible.
- The widget supports any number of tiles (30, 60, 90...). It will create more rows automatically.
