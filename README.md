# notchlens-site

Landing page and privacy policy for **NotchLens**, a macOS app that turns the MacBook notch into a developer launchpad.

Static HTML + CSS, no build step. Served with GitHub Pages from `main` (root).

- `index.html` / `es/index.html` — landing (English / Spanish) with an interactive island demo and accent picker
- `privacy.html` / `es/privacy.html` — privacy policy (required for the Mac App Store listing)

Language: pages are linked with `hreflang`. A first visit from a Spanish browser goes to `/es/`; the EN/ES switcher saves the choice in `localStorage`.
- `assets/` — favicon and screenshots

The app's source code lives in a separate private repository.
