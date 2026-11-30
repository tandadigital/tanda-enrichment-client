# TANDA Digital: Claude plugins for clients

> **For approved TANDA Digital clients only.** This repository is public so clients can install it,
> but it is proprietary software, not open source. Using it requires an active account on the TANDA
> enrichment service, which TANDA Digital sets up for each client. See [LICENSE](LICENSE). Without an
> approved account the plugin does nothing: sign-in is refused.

## Install
In Claude: Customize → Plugins → Add marketplace → paste this repository's address, then install
**tanda-enrichment**. Open the plugin → Connectors → Connect, and sign in with the email TANDA added
to your account (you get a one-time code by email).

## Before the first job
Open https://enrich.tanda.digital/settings (same sign-in) and:
1. Share your sheets, or one Google Drive folder that holds them, with the address shown there, as Editor.
2. Paste the API keys you have (the page says which jobs need which) and click **Test keys**.
3. Enter your Slack channel ID: job start and finish messages are posted there.

Then ask Claude, e.g. "Find 3 decision-makers with verified emails for the companies in <sheet link>".

## Access and support
Accounts, allowances and access are managed by TANDA Digital. To get access, add a teammate, or
report a problem, contact your TANDA Digital account manager.

Copyright (c) 2026 TUDOR MARKETING SERVICES SRL (TANDA Digital). All rights reserved.
