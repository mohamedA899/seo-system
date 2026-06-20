# SEO Ops

A self-contained SEO management tool: strategy notes, an adaptive task library (55+ tasks across Technical, Content, Links, Local, and UX), recurring task tracking, and a cross-site "what's due" view. Adapts its task plan to each site's niche, market, size, CMS, and status.

Single HTML file. No build step, no server, no dependencies to install.

## Run it locally

Just open `index.html` in any browser. That's it.

## Deploy to GitHub Pages (free hosting)

1. Create a new repository on GitHub (e.g. `seo-ops`).
2. Upload `index.html` (and this `README.md`) to the repository — either via the GitHub web UI ("Add file" → "Upload files") or via git:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/seo-ops.git
   git push -u origin main
   ```
3. In the repository, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to "Deploy from a branch".
5. Set **Branch** to `main` and folder to `/ (root)`. Click **Save**.
6. Wait 1-2 minutes. Your site will be live at:
   ```
   https://YOUR-USERNAME.github.io/seo-ops/
   ```

## Important: how data storage works

This app saves all your sites, tasks, and strategy notes using your **browser's local storage**. This means:

- Your data stays on the device and browser you used to enter it.
- It does **not** sync between devices, or between different browsers on the same device.
- Clearing your browser's site data/cache will erase everything you've entered.
- There is no login and no account — anyone with the URL who opens it on their own browser sees an empty workspace, not your data.

If you need multiple people or devices to share the same data, this version isn't built for that — it would need a real backend (a database and accounts), which is a separate project.

## What this doesn't do

- No push notifications, email, or SMS reminders. Due/overdue tasks only show when you open the app — there's no background alarm.
- No multi-user accounts or permissions.
- No automatic data backup. Consider periodically exporting your data manually if it matters to you (see note below).

## Editing the task library

All 55+ tasks live inside `index.html` in the `TASK_LIBRARY` constant near the top of the `<script type="text/babel">` block. Each task has:

```js
{
  id, title, category, phase, default_frequency,
  applies_if: { market, niche_tags, min_size, max_size },
  priority_weight,
  cms_instructions: { wordpress: [...], shopify: [...], generic: [...] },
  editable: true
}
```

Add, remove, or edit entries directly in that array to change what the system suggests for new sites. Existing sites' generated tasks won't retroactively change — use "Regenerate plan from profile" in Site Settings if you want a site to pick up new library entries.
