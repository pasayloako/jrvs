# JARVIS by Selov

`index.html` is a static browser assistant for Vercel. Deploy the folder containing `index.html` and `vercel.json` as an **Other** project, with no build command or output directory. Add a Pollinations API key in the app's Settings to enable chat.

`jarvis.py` and `requirements.txt` are the original Python desktop client and its dependencies. Vercel does not run that desktop app. Run `python jarvis.py` in a compatible desktop environment.

The browser key and conversation history are saved in local browser storage. The browser app does not provide desktop-only file analysis or OS app launching.
