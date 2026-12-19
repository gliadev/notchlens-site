# notchlens-site

Landing page and privacy policy for **NotchLens**, a macOS app that turns the MacBook notch into a developer launchpad.

Static HTML + CSS, no build step. Served with GitHub Pages from `main` (root).

- `index.html` / `es/index.html` — landing (English / Spanish) with an interactive island demo and accent picker
- `support.html` / `es/support.html` — support page: contact (support@gliadev.dev) and FAQ. It is the App Store support URL
- `privacy.html` / `es/privacy.html` — privacy policy (required for the Mac App Store listing)

Language: pages are linked with `hreflang`. A first visit from a Spanish browser goes to `/es/`; the EN/ES switcher saves the choice in `localStorage`.
- `assets/` — app icon (favicon, apple-touch-icon), screenshots and Open Graph images (`og-en.jpg`, `og-es.jpg`, 1200×630)

Locally it lives in `NotchLens/web/` next to the app project, but it stays a separate public repo.

The app's source code lives in a separate private repository.
