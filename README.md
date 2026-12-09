# JARVIS by Selov

A static, browser-based personal assistant, prepared for deployment on Vercel. The original Windows/Python desktop client is preserved under `desktop/`; Vercel serves the browser client in `index.html` and does not run the desktop app.

## Deploy to Vercel

1. Upload this project to a Git repository, then import that repository in Vercel.
2. Set the project root to the folder containing `index.html` and `vercel.json`.
3. Choose **Other** as the framework preset. Leave the build command and output directory empty; this is a static site and needs no build step.
4. Deploy. The site opens at the deployment URL.
5. Open **Settings** in the app, add a Pollinations API key, and save. Get a key at <https://enter.pollinations.ai/keys>. Chat requires a valid key; the previous default API was unavailable and has been removed.

The API key is stored in that browser's local storage and sent to Pollinations from the browser. Do not save it on a shared device. Conversations and settings are also local to each browser and are not synced to Vercel.

## Browser version notes

The chat, local conversation history, weather lookup, web search shortcuts, speech synthesis, and supported-browser microphone input run in the browser. Desktop-only file analysis, operating-system app launching, background wake-word listening, and local Piper voices are not provided by Vercel.

## Desktop client

The Windows/Python version is in `desktop/`. Install dependencies from `desktop/requirements.txt` in a compatible desktop environment and run `python desktop/jarvis.py`. It is not a Vercel serverless app; several dependencies require desktop audio or OS support.
