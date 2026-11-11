# City Church Project

A one-page website for City Church Project, a nonprofit equipping churches and ministries to transform cities together.

Tagline: **One Body. One Mission. One Kingdom.**

## Structure

```
index.html            # The whole one-page site
css/styles.css        # Design system (gold #E9A664 from the logo, cream, navy)
js/main.js            # Nav, scrollspy, What We Do tabs, reveal, forms
assets/
  logo-full-cream.png # Full logo, as used in the hero
  logo-mark-cream.png # Logo mark, as used in the header/footer
  jamie-lindsay.jpg   # Founder photo
```

No build step. No framework. Open `index.html` locally, or deploy the repo as-is.

## Deploy

- **GitHub Pages:** Repo Settings → Pages → Deploy from a branch → `main` / `/ (root)`. The site is live at `https://<owner>.github.io/city-church-project/`.
- **Vercel / Netlify / Cloudflare Pages:** import this repo, no build command, publish directory is the repo root.

## Forms and links

- **Book a Call** — name, email, church/ministry, topic, notes (in `index.html`, handled in `js/main.js`). Prepared, not yet live — set `FORM_ENDPOINTS.call` in `js/main.js` to a real endpoint (Formspree / Netlify Forms) and test one submission. Until then, submitting shows plainly that the form isn't connected yet and nothing is sent.
- **Sign Up to Partner** — name, email, interest, city. Same: prepared, not live until `FORM_ENDPOINTS.signup` is set.
- **Give** — live: links to the Zeffy donation form at https://www.zeffy.com/en-US/donation-form/donate-to-mobilize-the-church (hero button, Partner form, footer).
- **Newsletter** — live: links to the Mailchimp signup at http://eepurl.com/ikdG8D (Connect card + bottom section). There is no on-page newsletter form anymore; `FORM_ENDPOINTS.newsletter` is unused.

## Still needed before public launch

- Podcast URL (the Connect card currently says "Coming soon")
- Contact email / domain (a CCP email is being set up; Book a Call + Partner forms will send there once it exists)
- Fiscal-sponsorship terms, eligibility, and application steps (not in the source — deliberately not stated on the page yet)
- Domain, if you want one instead of the GitHub Pages address

## Source

Content — mission, vision, the four What We Do pillars (Fiscal Sponsorship, Shared Kingdom Purpose, Supportive Services, Biblical Teaching), and founder Jamie Lindsay's bio — comes from the Website Content document provided for this project. Gold `#E9A664` is sampled from the logo itself.
