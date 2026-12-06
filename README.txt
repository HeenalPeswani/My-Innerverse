# My Innerverse — first private journal prototype

## What this version does
- Installs to an Android home screen as a web app (PWA) when hosted over HTTPS.
- Saves entries locally in this browser using IndexedDB.
- Encrypts journal data with AES-GCM; the encryption key is derived from the PIN using PBKDF2.
- Includes free writing, mood, daily prompts, gratitude, calendar, search, and encrypted backup export.
- Does not send journal entries to a server.

## Important limitations
- This is a first browser-based version, not a native Android APK.
- Biometric unlock is not included in this version.
- If the PIN is forgotten, the encrypted entries cannot be decrypted.
- Clearing site/browser data can erase the journal. Keep the encrypted backup somewhere private.
- The PIN protects the encryption key, but device security and browser security still matter. Use a strong phone screen lock.
- Test carefully before relying on it for important writing. Do not store highly sensitive information in an early prototype.

## Publish with GitHub Pages
1. Create a new **public** repository named `my-innerverse` (the source code contains no journal entries or secrets).
2. Upload `index.html`, `manifest.webmanifest`, and `service-worker.js` to the repository root.
3. In repository **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then Save.
4. Wait for GitHub Pages to publish. Open the Pages URL in Chrome on your Android phone.
5. In Chrome, use **⋮ → Add to Home screen** or **Install app**.

The journal data is stored in the browser on the phone, not in the GitHub repository. Do not add journal exports or PINs to GitHub.
