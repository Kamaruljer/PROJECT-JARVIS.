PROJECT JARVIS V1.2 — ANDROID VOICE ASSISTANT

Files:
- index.html
- manifest.json

NEW IN V1.2:
- Automatic spoken replies (SpeechSynthesis)
- "Hey JARVIS" wake phrase while the page is open and visible
- After wake phrase, speak a Malay command
- Attempts to restart recognition when the browser ends a listening session
- Attempts to keep the screen awake while wake mode is enabled

INSTALL / UPDATE:
1. Replace the existing index.html in the GitHub repository with this version.
2. Keep manifest.json as-is.
3. Commit the change.
4. Wait for GitHub Pages to redeploy, then refresh the JARVIS website.

IMPORTANT LIMITATIONS:
- Wake word is not always-on when the phone is locked, the page is backgrounded, Chrome is closed, or Android stops the browser.
- Android Chrome speech recognition support and continuous listening behaviour can vary.
- Microphone permission and internet connection may be required.
- Speech voice and accent depend on Android text-to-speech voices installed on the phone.
- The Gemini API key remains stored in this browser's localStorage in this prototype. Do not expose the key in GitHub or screenshots.
