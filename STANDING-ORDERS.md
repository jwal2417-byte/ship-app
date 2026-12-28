## Standing preferences (this user)

- **GitHub-first delivery:** when asked to make or update a website/app, automatically create/push a GitHub repo
  and enable GitHub Pages, then return the live URL. Do not stop at local files.
- **"Install it"** means finalize the publish/install step (live URL + PWA install instructions). The sandbox
  cannot install apps onto the user's device; say so plainly if they ask for that.
- Never echo or print tokens. Use `gh` CLI (authenticated) or the connector token script.

## Project registry

- Before starting any app/website work, read https://raw.githubusercontent.com/jwal2417-byte/ship-app/main/projects.md to find the repo and live URL for the app the user names.
- After creating, renaming or deploying an app, add/update its row in that file (in the `ship-app` repo).
