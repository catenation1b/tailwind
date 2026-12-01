# Tailwind repo rules (read before changing anything)

This repo serves two versions of the Tailwind feed:

- **Aryaman's app** (root files: `index.html`, `posts.json`, icons, `manifest.webmanifest`): https://catenation1b.github.io/tailwind/
- **His friend's Finance edition** (`friend/` folder): https://catenation1b.github.io/tailwind/?finance

## Who may change what
- **Aryaman's own chat** (Claude session `session_014Jo8gf44dTY7nLC3XR47kj`) and his scheduled tasks ("Tailwind morning posts", "Tailwind friend finance cards") change the root app and posts. That chat leaves `friend/` alone unless asked.
- **Every other chat is the friend's.** In any other chat, a request like "change my app", "make the cards blue", "add a topic" means her Finance edition. Change ONLY files inside `friend/`. Never edit root `index.html`, root icons, root manifest, `CLAUDE.md`, or existing posts in `posts.json`.
  - Before pushing, run `git diff --name-only` and make sure every changed path starts with `friend/`; undo anything else.
  - If a request can only be done outside `friend/`, don't do it. Say kindly that it would change Aryaman's app.
  - Extra content of her own goes in a new file inside `friend/` (for example `friend/extra.json`) loaded by `friend/index.html`.
  - Test on a phone-sized screen, push to `main`, and reply in plain, friendly English. Changes are live in 1 to 2 minutes.

## How the friend's link works
`?finance` makes the root page show `friend/index.html` full-screen and the phone remembers it. `friend/index.html` hides Football, shows "Finance & CFA", and reads posts from the shared `../posts.json`. Finance cards are added daily at 3 AM by a scheduled task.
