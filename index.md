# Privacy policy for Kerbwise

*Last updated: 15 November 2026*

Kerbwise is a browser extension that checks web pages for accessibility problems. It works entirely on your computer.

**What it reads.** When you press Scan, Kerbwise reads the page you chose (its HTML structure, text and styles) and takes screenshots of the visible tab to illustrate problems. This happens locally in your browser.

**What it stores.** Scan results, screenshots, notes, brand settings and your licence key are stored in your browser (IndexedDB and extension storage). They never leave your device. Removing the extension deletes them. You can also delete any client or scan inside the app.

**What it sends.** Nothing about your pages or clients is sent anywhere. Yuktix Labs runs no servers for this extension and collects no analytics, tracking or advertising data. The only network requests the extension makes on its own are:
- Licence checks to your licence provider (Gumroad or Lemon Squeezy) containing your licence key, when you activate and about every two weeks after.
- Requests you start: fetching a client's sitemap or loading pages you asked it to scan.

**Permissions.** `activeTab`, `scripting` and optional site access let it test the pages you choose; `storage` and `unlimitedStorage` keep your projects; `sidePanel` shows the interface; `alarms` and `notifications` power re-audit reminders; access to the licence provider's API validates your key.

**Contact.** Open an issue at https://github.com/yuktixlabs/kerbwise-privacy/issues or use the support contact on the Kerbwise Chrome Web Store page.
