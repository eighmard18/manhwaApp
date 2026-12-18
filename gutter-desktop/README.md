# Gutter desktop

Electron wrapper around the Gutter reader (MangaDex API). Works on Windows, macOS and Linux.

## Run it
    npm install
    npm start

## Build an installer (on the OS you are targeting)
    npm run dist
Output goes to `dist/`: `.exe` (installer and portable) on Windows, `.dmg` on macOS, `.AppImage` on Linux.

## No local setup
Push this folder to GitHub. The workflow in `.github/workflows/desktop.yml` builds all three
platforms; download the files from the run's artifacts.

Requests to the API are allowed by `main.js`, so no CORS proxy is needed.
