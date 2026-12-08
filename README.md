<img src="public/icons/icon-192x192.png" alt="Creator Hive icon" width="96">

# Creator Hive

The web app of Creator Hive, a 2025 project of mine around [Rendr](https://github.com/ayoubElomari/rendr-beta-v1.3.1): an engine made videos, and a creator opened this app on their phone to pick up the day's batch and post it. I wrote it mostly by hand, with some help from AI. It never had users, and I stopped to work on Rendr.

## What it does

- Signs a creator in with email or Google
- Shows the day's videos as a full-screen vertical feed
- Copies a video's title or tags with one tap, downloads the file and ticks it off
- Colours the interface after the creator's tier
- Installs on a phone as a web app

The dashboard page is a placeholder.

## Stack

React 19 with the React Compiler, React Router 7, Vite 7 and Sass. `functions/api` forwards requests to the backend on Cloudflare Pages.

## Running it

```
npm install
npm run dev
```

The engine and the backend are not public and the backend is no longer hosted, so on its own the app stops at the login page.

## Status

Old and unfinished. Published to be read.
