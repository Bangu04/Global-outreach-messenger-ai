# Global Outreach Messenger AI — GitHub Pages package (v0.2)

## Publish from an Android phone
1. Sign in at https://github.com.
2. Create a new **public** repository named `global-outreach-messenger-ai` (do not initialize it with a README, license, or .gitignore because this package already contains a README).
3. Open the new repository, choose **Add file → Upload files**.
4. Extract this ZIP on your phone first, then upload the contents of this folder (index.html, app.js, style.css, README.md, docs/, extension/). Make sure `index.html` is at the repository root, not inside another folder.
5. Commit the upload to the `main` branch.
6. Open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and folder `/ (root)`, then Save.
7. Wait for GitHub Pages to publish. The URL normally looks like `https://YOUR-GITHUB-USERNAME.github.io/global-outreach-messenger-ai/`.

## Gmail OAuth setup after publishing
- In Google Cloud Console, create/select a project and enable the Gmail API.
- Configure the OAuth consent screen and add your own Gmail account as a test user if the app is in Testing.
- Create an OAuth client of type **Web application**.
- Add the exact published Pages origin (scheme + host, no path) as an Authorized JavaScript origin, for example `https://YOUR-GITHUB-USERNAME.github.io`.
- Copy only the OAuth Client ID into the app's Gmail setup. Never put a client secret in this static website.
- Google may require extra consent configuration or verification. Authorize only from Google's own consent screen.

## Important limits
- This is a static, browser-only dashboard. Contact records remain in the current browser's local storage and are not synced to a server. Export CSV backups and avoid storing sensitive personal information.
- Gmail access token is held in page memory during the session; no backend token storage is provided.
- The research buttons open public search pages. They do not scrape or verify organizations.
- Gmail feature creates drafts only. The user must review and send manually.
- No automatic bulk messaging, private inbox scraping, account takeover, or social-platform DM automation.
- The extension folder is a separate Chromium extension package; GitHub Pages does not install it automatically.
