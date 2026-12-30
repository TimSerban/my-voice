# My Voice | A bridge to connection

A standalone, touch-friendly communication board. No account, build tools, external scripts, analytics, or server database required. This is a prototype, not clinically validated AAC or a medical decision tool.

## Publish on GitHub Pages
1. Create a new **my-voice** repository in your GitHub account. The generic code contains no personal information. Do not upload patient details or family photos.
2. Upload `index.html`, `manifest.json`, `icon.png`, and `sw.js` at the repository root. Commit to `main`.
3. Under Settings > Pages > Build and deployment, choose Deploy from a branch, `main`, `/ (root)` and Save. Use the published HTTPS URL displayed by GitHub.
4. On an iPad or iPhone, open the published URL in Safari, choose Share > Add to Home Screen (enable Open as Web App if offered). Open the app first, then personalize on that device. A cached copy can work offline after initial loading; test offline before relying on it.
5. Optionally put a link on a password-protected Squarespace page. That does not password-protect the GitHub Pages URL itself. If actual access control is required, host the app directly behind authentication instead. Avoid embedding in an iframe because speech and storage behavior may differ.

## Family setup
- Choose 2 or 4 choices per page first. Use Simple mode to show only everyday needs and my people; turn it off to show faith, feelings, relationships, quality of life, treatment, end-of-life, and legacy topics.
- Tap Family setup > Add a person or phrase. Enter a button name and the words it should express, optionally select a photo from the device, then tap Done. Find it under My people. Up to eight personal choices. Blank fields are not shown.
- Photos are resized locally; names and photos stay in browser local storage. They are not encrypted by this app and are not shared between devices. Clearing browser data can erase settings. Use a trusted device and get permission for photos. No messages are saved or uploaded by this app. Hosting providers may retain ordinary access logs.
- Speech is off by default. Tap Speak after checking the selected phrase, or enable immediate speech if appropriate. Only local English voices reported by the browser are used. Speech may be unavailable; the large text message remains usable. Check volume and voice on the actual device.
- Erase personal choices and settings in Family setup when no longer needed.

## Clinical use
Use with the consent of the person needing assistance and guidance from their care team/AAC specialist. Establish reliable selection/yes/no first; allow the person to rest, offer few choices and confirm intended messages. Do not use an isolated selection as consent, refusal or advance directive. Consult clinicians and a priest about treatment and sacramental questions. The tool does not diagnose, monitor, or send alerts, and does not support eye-gaze hardware. Do not rely on it as the only way to signal urgent needs. Keep a paper backup.

## Updating
Edit the `groups` array in index.html to change the standard phrases. Keep the existing storage key to preserve local personalization. Increment CACHE in sw.js when updating the app shell and verify fresh online and offline loads.

## Version 1.1
A full-width Home button stays available on every communication board, and selected messages are larger and centered. Returning Home preserves the selected message until Clear is tapped. Existing family personalization is preserved.
