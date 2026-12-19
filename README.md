# Local Presence Point — marketing site

A static, single-page marketing site. No framework, no build step.

```
index.html   markup only
styles.css   all styles (light + dark mode tokens, responsive rules)
script.js    all behavior (calculator, examples switcher, launch form, booking reveal)
```

## Run locally

- **Quickest:** double-click `index.html` (or open it in a browser).
- **Any static server** (recommended for testing like production):

  ```sh
  cd local-presence-point
  python3 -m http.server 8000   # then visit http://localhost:8000
  # or: npx serve .
  ```

## Deploy

Upload the folder to any static host. Example with Vercel:

```sh
npm i -g vercel
cd local-presence-point
vercel        # preview
vercel --prod # production
```

Netlify, Cloudflare Pages, GitHub Pages, or any plain web server work the same way.
No build command is needed; the output directory is the project root.

## Placeholders to fill before launch

- [ ] **Footer contact** — add your email / phone in `index.html` where the
      `<!-- TODO: add your contact details here -->` comment is (inside `.foot-contact`).
- [ ] **Hero business card phone number** — `(718) 555-0100` in `index.html` is a
      placeholder; replace it or remove it.
- [ ] **Real photos** — the four placeholder photos live in `LPP_IMAGES` at the end of
      `script.js` (`reception`, `interior`, `retail`, `salon`). Replace each value with a
      path or URL to your own image.
- [ ] **Resend form endpoint** — the launch form currently only copies the message to the
      visitor's clipboard. Search `script.js` for
      `TODO: replace clipboard copy with Resend form endpoint`.
- [ ] **Example names** — the three examples are illustrative (Harborview Psychiatry,
      Corner & Vine Gifts, Studio Nine Hair). Keep them labeled "illustrative" unless you
      have written permission to show real client work.

## Notes

- The Calendly booking link (`https://calendly.com/obasola-samson/30min`) is set once as
  `CALENDLY_URL` in `script.js` and is only added to the page after the launch form is
  submitted successfully.
- Fonts (Sora, Public Sans) load from Google Fonts; the page falls back to system fonts if
  that is unavailable.
