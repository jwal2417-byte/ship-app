---
name: ship-app
description: Standing default for this user — when they ask to make, build, or update a website or app, create or push it to their GitHub, enable GitHub Pages, and return the live link. When they say "install it", treat that as the deploy/install step (GitHub + Pages/PWA) and confirm what is installed.
version: "1.0.0"
---

# Ship App — GitHub-first build, publish, and install

This user's standing preference: **every website or app request ends with the work in a GitHub repo and a live link**,
without them having to ask separately. "Install it" means the same thing: publish/install, don't just leave files.

## Workflow (run without asking unless something is destructive)

1. **Build** the site/app in `/workspace/<slug>/` (self-contained, no external deps unless required).
   - Static HTML/CSS/JS: single `index.html` is enough.
   - For installable apps add `manifest.webmanifest`, `service-worker.js`, and `icons/` (PWA pattern).
2. **Pick repo name** = slug (ask only if ambiguous). Create if it doesn't exist:
   ```bash
   gh repo create <name> --public --source=/workspace/<slug> --remote=origin --push
   ```
   If `gh` auth is missing, fall back to `~/.codebuddy/skills/github-connector/scripts/get_token.sh github` and the REST API.
3. **Enable Pages** from `main` root:
   ```bash
   gh api -X POST repos/<owner>/<repo>/pages -f 'source[branch]=main' -f 'source[path]=/'
   ```
   (If 409/422 "already exists", `gh api -X PUT ...` to update the source branch.)
4. **Wait for deployment** (poll the Pages URL until HTTP 200, up to ~2 min), then report:
   repo URL + live URL.
5. **"Install it"** = the live URL is the install surface:
   - PWA: user opens the link → browser install prompt / "Add to Home Screen".
   - If the user meant a local install, say clearly: this sandbox cannot install to their device; the PWA
     install from the live URL is the supported path.

## Auth

- Prefer `gh` (already authenticated as the user's account).
- Never print tokens. Personal token lives in `gh` config; connector token via `get_token.sh github`.

## Good defaults

- Commit messages: concise, imperative. Public repo unless user says private.
- Default branch `main`. Do not leave a stray `master`.
- Add a minimal `README.md` with the live URL and how to run locally.
- Return the live URL in the final reply; no need to ask "should I deploy?" — that is the standing instruction.
