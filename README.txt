PROJECT JARVIS V1.1 — Android web prototype

FILES
- index.html: complete interface and browser-side Gemini connection
- manifest.json: installable web app metadata

DEPLOY ON GITHUB PAGES
1. Create a repository named PROJECT-JARVIS.
2. Upload index.html and manifest.json to the repository root.
3. Repository Settings > Pages > Deploy from a branch > main > /(root) > Save.
4. Open the published HTTPS GitHub Pages URL on Android Chrome.
5. Optional: Chrome menu > Add to Home screen / Install app.

ENABLE AI
1. Open https://aistudio.google.com/ in your browser.
2. Sign in and create a Gemini API key if the free tier is available to your account.
3. Paste it into AI Brain Settings inside JARVIS and save.
4. Test with a simple greeting.

IMPORTANT SECURITY
This version calls Gemini directly from the browser. The API key is stored in localStorage and can be extracted by anyone with access to the browser/device or page source. Do not publish your key in GitHub files, screenshots, or chats. For safer use, a backend/proxy is needed; that may require a hosting service and may not remain free.
Free-tier availability, supported models, quotas, and billing rules can change. Check Google AI Studio / Gemini API pricing before use.

MEMORY
Approved memory items are stored locally in this browser. Recent chat history (up to 40 messages) is stored locally in this browser. Use the 'Padam sejarah chat' button to clear it. Memory does not sync to another phone or automatically infer every detail.
