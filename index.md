# Privacy policy for Kerbwise

*Last updated: 20 November 2026 (version 1.1.0)*

Kerbwise is a browser extension that audits web pages for accessibility, SEO, speed, security and design, and produces reports. It works entirely on your computer.

**What it reads.** When you press Scan, Kerbwise reads the page you chose (its HTML structure, text, styles and the scripts it has loaded) and takes screenshots of the visible tab to illustrate problems. This happens locally in your browser.

**Security check and design score.** When you scan, Kerbwise also reads the page's own scripts (already loaded in your browser, re-read from the browser cache or the same site) to look for exposed keys and secrets and to list API endpoints, and it measures fonts, colours, spacing and images to compute a design score. This is passive: it never submits forms, never calls the site's endpoints and never tries to log in or break in. Any key found is masked (only the first and last characters are shown) and stays on your device. The SEO check also reads the page's own metadata and requests the site's public robots.txt and sitemap.xml from the same site, and the speed check reads timing and file-size data the browser already collected. Nothing is sent to us or to anyone else. You can turn each check off in Settings.

**What it stores.** Scan results, screenshots, notes, brand settings (including a logo you upload) and your licence key are stored in your browser (IndexedDB and extension storage). They never leave your device. Removing the extension deletes them. You can also delete any client or scan inside the app.

**What it sends.** Nothing about your pages or clients is sent anywhere. Yuktix Labs runs no servers for this extension and collects no analytics, tracking or advertising data. The only network requests the extension makes on its own are:
- Licence checks to our payment provider, Dodo Payments, containing your licence key, when you activate and about every two weeks after.
- Requests you start: fetching a site's sitemap or loading pages you asked it to scan.
- The same-site robots.txt and sitemap.xml requests described above.

**Permissions.** `activeTab`, `scripting` and optional site access let it test the pages you choose; `storage` and `unlimitedStorage` keep your projects; `sidePanel` shows the interface; `alarms` and `notifications` power re-audit reminders; access to the Dodo Payments API validates your licence key.

**Contact.** Open an issue at https://github.com/yuktixlabs/kerbwise/issues or email yuktixlabs@gmail.com.
