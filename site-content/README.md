# site-content

Public website content for www.cmdash.com, served without a deploy. The portal
fetches this directory from raw.githubusercontent.com every 5 minutes, starting
with `manifest.json`. A change shows on the site within about 10 minutes of the
push (5 for the portal, up to 5 more for GitHub's raw-file cache).

| File | Page | Replaces the copy baked into the image |
|---|---|---|
| `events.json` | /events and each /events/<id>/calendar.ics | docs/events.json |
| `posts/<slug>.md` | /blog/<slug>, /blog, tags, feed, sitemap | apps/portal/content/posts/<slug>.md (or adds a post) |
| `community/code-of-conduct.md` | /community/code-of-conduct | docs/community/code-of-conduct.md |

Rules (the portal enforces them; a tree that breaks one is not served at all,
and the site keeps the last good version):

- Only the names above: `.md` or `.json`, letters, digits, `.`, `_`, `-`; no subdirectories.
- `manifest.json` lists every content file, exactly. Regenerate it with
  `node scripts/site-content/validate.mjs <this dir> --write-manifest` from a
  checkout of bgovanlu/cmdash. A file not in the manifest is not published.
- At most 512 KB per file, 4 MB in total, 500 files.
- A post needs front matter with title, date (YYYY-MM-DD), description, author
  and at least one entry in `sources`. Every source must be a page on the site
  (`/pricing`, `/docs/...`, `/changelog`, `/blog/<slug>`) or a file the portal
  image ships (docs/user, docs/developers, docs/compliance, docs/legal, ...).
- Removing a file brings back the baked-in copy; a baked-in post cannot be removed from here.

Before every push: `node scripts/site-content/validate.mjs <this dir>`.
To undo a change: `git revert` the commit and push.
Runbook: docs/runbooks/site-content-updates.md in bgovanlu/cmdash.
