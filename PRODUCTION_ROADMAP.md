# Production roadmap

## v0.2 delivered in this package
- Public search launch links for manual organization research (not a scraping API).
- Contact deduplication by normalized email address.
- Recipient categories, contact-basis field, notes and status tracking.
- Personalized email draft composition.
- Optional Google OAuth browser flow for Gmail API draft creation using `gmail.compose`; requires the owner's Google Cloud OAuth Client ID and a registered HTTPS origin.
- Follow-up date records and basic campaign analytics.
- CSV import/export with quoted-field parsing.

## Next production stages
1. Deploy the static dashboard to an HTTPS host and complete Google OAuth consent configuration.
2. Add a secure backend/database only after a genuinely free, sustainable hosting option is confirmed; use encrypted server-side tokens if a backend is introduced.
3. Add public-source capture with source URL, retrieval date and human verification. Do not scrape private data or bypass robots/access controls.
4. Add opt-out/suppression management, audit log, data export/deletion and retention controls.
5. Explore Yahoo and social channels only through currently supported official APIs and explicit user authorization. Telegram messaging must be opt-in.

Never collect passwords, session cookies, OTPs or private account tokens. Never automate unsolicited mass DMs or bypass platform limits.
