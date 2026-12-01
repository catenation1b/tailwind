# Tailwind repo rules

This repo serves two versions of the Tailwind feed on GitHub Pages:

- **Aryaman's app** (root): `index.html`, `posts.json`, icons, `manifest.webmanifest`. Link: https://catenation1b.github.io/tailwind/
- **Friend's app** (`friend/` folder): `friend/index.html`, `friend/manifest.webmanifest`. Her link: https://catenation1b.github.io/tailwind/?finance (the root page shows friend/ inside a full-screen frame when ?finance is used; that phone remembers it). friend/ also works directly.
  It shows every topic except Football, plus "Finance & CFA", and reads posts from the shared `../posts.json`.

## If you are working for the friend
- Change ONLY files inside `friend/`. Never edit root `index.html`, root icons, root manifest or anything outside `friend/`.
- Posts are shared: do not edit or delete existing posts in `posts.json`. Finance cards (`"t":"finance"`) are added by the 3 AM scheduled task and only show on the friend's app.
- If the friend wants her own extra content, put it in a new file inside `friend/` (for example `friend/extra.json`) and load it from `friend/index.html`.

## If you are working for Aryaman
- Root files are his. Leave `friend/` alone unless he asks.
