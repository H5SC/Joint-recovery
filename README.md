# Joint Recovery

A free, private daily log for knee and hip replacement recovery. One static page, no build step, no server, no accounts. All data stays in the browser on the person's phone (localStorage + IndexedDB for photos); backups are a JSON file they save themselves.

Files: index.html (the whole app), manifest.webmanifest + icons (home-screen install), sw.js (offline), vercel.json (no-cache headers so updates show up).

Deploy: create a Vercel project from this folder with Framework = Other, no build command, output = root. Or `npx vercel --prod` from this folder.

Not medical advice. Users should follow their surgeon's and therapist's instructions.
