# Global Outreach Messenger AI — v0.2.1

## Publish this existing repository with GitHub Pages
The website files are already at the repository root. A GitHub Actions workflow has been added at `.github/workflows/pages.yml`.

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **GitHub Actions** as the source.
4. Save. The workflow runs automatically on the next push to `main`; you can also run it from **Actions → Deploy website to GitHub Pages → Run workflow**.
5. After a successful deployment, open the Pages URL shown in the workflow. For this repository it should be `https://bangu04.github.io/Global-outreach-messenger-ai/`.

If GitHub asks to enable Pages or update repository Actions permissions, allow the standard Pages deployment workflow. No paid hosting is required for a public GitHub Pages site.

## Gmail draft setup
Gmail draft creation is not active until the owner configures Google OAuth.

1. Open Google Cloud Console: https://console.cloud.google.com/
2. Create/select a project and enable **Gmail API**.
3. Configure the Google Auth Platform consent screen. While the app is in Testing, add the Gmail account you will use as a test user.
4. Create an OAuth client with application type **Web application**.
5. Add this Authorized JavaScript origin: `https://bangu04.github.io` (origin only; do not add the repository path).
6. Copy the OAuth **Client ID** (not a client secret) into the dashboard's Gmail setup.
7. Select **Connect Gmail** and approve the `gmail.compose` permission on Google's own consent screen.

Do not put a client secret in this static website. Never share a password, OTP, recovery code or access token in chat. Google may require additional consent-screen configuration or verification depending on the account and publication status.

## What this version does and does not do
- The dashboard stores contacts in the current browser's local storage. It does not sync records to a server; export CSV backups.
- Research buttons open Google/Bing search pages. They do not automatically collect or verify contacts.
- Gmail integration creates drafts only. You review and send them manually.
- The extension popup is a separate Chromium extension. It is not installed by publishing the website, and its contacts are stored separately from the website's contacts.
- No automatic bulk sending, private inbox scraping, account takeover or unsolicited social-platform DM automation.


### Important: ChatGPT Gmail connection vs website connection
Connecting Gmail to ChatGPT allows ChatGPT to create drafts in the connected mailbox, but it does not give a separately hosted GitHub Pages website access to that connection. The website runs in the visitor's browser and must use its own Google OAuth authorization (Client ID and approved origin) before its **Prepare draft** action can call Gmail. The website must never receive ChatGPT connector credentials or a Gmail password. If Google Cloud setup is blocked by a billing prompt, do not add a card or enable paid services; the dashboard can still research via public search links and prepare copyable/local email drafts until OAuth is available.
