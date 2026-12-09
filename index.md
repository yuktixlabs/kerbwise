# Privacy policy for Kerbwise

*Last updated: December 2026 (version 1.2.0)*

Kerbwise is a browser extension that audits websites for accessibility, SEO, speed, security and design, and turns the results into branded PDF reports. It works on your computer. Yuktix Labs ("we") does not run servers for this extension and does not collect your data.

## What Kerbwise reads
When you press Scan, Kerbwise reads the page you chose (its HTML structure, text, styles and metadata) and takes screenshots of the visible tab to illustrate problems. This happens locally in your browser.

## Checks Kerbwise runs
- **Security check and design score.** Kerbwise reads the page's own scripts (already loaded in your browser, or re-read from the browser cache or the same site) to look for exposed keys and secrets and to list API endpoints. It measures fonts, colours, spacing and images to compute a design score. This is passive: it never submits forms, never calls the site's endpoints and never tries to log in or break in. Any key found is masked (only the first and last characters are shown) and stays on your device.
- **SEO and AI search checks.** Kerbwise reads the page's own metadata and structured data. It requests the site's public robots.txt, sitemap.xml and llms.txt from the same site to check indexing and AI-search readiness.
- **Speed check.** Kerbwise reads timing and file-size data your browser has already collected.

You can turn each check off in Settings.

## What it stores
Scan results, screenshots, notes, brand settings (including your logo) and your licence key are stored in your browser (IndexedDB and extension storage). They never leave your device. Removing the extension deletes them. You can also delete any client or scan inside the app.

## What it sends
Nothing about your pages, scans, reports or clients is sent to us or to anyone else. We collect no analytics, tracking, advertising or usage data. The only network requests the extension makes are:

- **Licence checks.** If you buy the full edition, Kerbwise sends your licence key to our payment and licence provider, Dodo Payments, when you activate it and about every two weeks after, to confirm it is valid. The free edition makes no licence requests.
- **Requests you start.** Fetching a client's sitemap or loading pages you asked Kerbwise to scan.
- **Google PageSpeed (optional, off by default).** Only if you turn on "Add Google PageSpeed to scans" in Settings and allow access to Google, Kerbwise sends the address of the page being scanned, and your own Google API key if you entered one, to Google's PageSpeed Insights service. The result is shown in the report. Google's privacy policy applies to that request. Nothing else is sent, and nothing is sent to us.

## Payments
Purchases are handled by Dodo Payments through a secure checkout. We never see or store your card details. Dodo Payments' privacy policy applies to your purchase data.

## Permissions
- `activeTab`, `scripting` and optional site access let Kerbwise test the pages you choose.
- `storage` and `unlimitedStorage` keep your projects on your device.
- `sidePanel` shows the interface.
- `alarms` and `notifications` power re-audit reminders.
- Access to Dodo Payments' licence API validates your key.
- Optional access to Google's PageSpeed API is requested only if you turn that feature on.

## Data we do not collect
We do not sell, share or transfer user data. We do not use data for advertising, credit or lending decisions, or any purpose unrelated to Kerbwise's single purpose of auditing websites and producing reports.

## Changes
If this policy changes, we will update this page and the date above.

## Contact
Yuktix Labs, Mandya, Karnataka, India
yuktixlabs@gmail.com
ceo@yuktix.in
