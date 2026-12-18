# City Church Project

A one-page website for City Church Project, a nonprofit equipping churches and ministries to transform cities together.

Tagline: **One Body. One Mission. One Kingdom.**

## Structure

```
index.html            # The one-page site (incl. Projects section)
warming-shelter.html  # Monroe County Warming Shelter Initiative landing page
css/styles.css        # Design system (gold #E9A664 from the logo, cream, navy)
js/main.js            # Nav, scrollspy, What We Do tabs, reveal, forms
assets/
  logo-full-cream.png     # Full logo, as used in the hero
  logo-mark-cream.png     # Logo mark, as used in the header/footer
  jamie-lindsay.jpg       # Founder photo
  city-of-monroe-logo.png # City of Monroe partner logo (use unaltered, on white/cream)
```

No build step. No framework. Open `index.html` locally, or deploy the repo as-is.

## Deploy

- **GitHub Pages:** Repo Settings → Pages → Deploy from a branch → `main` / `/ (root)`. The site is live at `https://<owner>.github.io/city-church-project/`.
- **Vercel / Netlify / Cloudflare Pages:** import this repo, no build command, publish directory is the repo root.

## Forms and links

- **Talk With Us** — name, email, church/ministry, topic, notes (in `index.html`, handled in `js/main.js`). Prepared, not yet live — set `FORM_ENDPOINTS.call` in `js/main.js` to a real endpoint (Formspree / Netlify Forms) and test one submission. Until then, submitting shows plainly that the form isn't connected yet and nothing is sent.
- **Sign Up to Partner** — name, email, interest, city. Same: prepared, not live until `FORM_ENDPOINTS.signup` is set.
- **Give** — live: links to the Zeffy donation form at https://www.zeffy.com/en-US/donation-form/donate-to-mobilize-the-church (hero button, Partner form, footer).
- **Warming Shelter Give** — live: Zeffy campaign at https://www.zeffy.com/en-US/donation-form/help-provide-warmth-safety-and-hope-this-winter, linked from the Projects section and embedded on `warming-shelter.html` (Jamie's embed code, with a link-button fallback).
- **Newsletter** — live: links to the Mailchimp signup at http://eepurl.com/ikdG8D (Connect card + bottom section). There is no on-page newsletter form anymore; `FORM_ENDPOINTS.newsletter` is unused.

## Projects

- **Monroe County Warming Shelter Initiative** — Dec 15–Mar 30, seven nights a week, 10:00 PM–6:00 AM. City Church Project leads coordination/administration/staffing/daily operations; MCOP is fiduciary partner; City of Monroe is a municipal partner (logo permission confirmed by email Dec 11, 2026 — use unaltered on white/cream). **Shelter sites are not yet defined (confirmed Dec 13) — the site says "shelter sites coming soon" and locations will be announced as soon as they're confirmed. Do not state locations until Jamie/Bradley provides them.** Jamie's volunteer Google Form is live at https://forms.gle/VkyPGaN7YbPhgsKd6 ("Warming Shelter Interest Form" — verified Dec 13; includes a "Becoming a Warming Shelter Site" option) and the Volunteer / Get Involved buttons point at it.

## Still needed before public launch

- Podcast URL (the Connect card currently says "Coming soon")
- Contact email (Talk With Us + Partner forms will send there once it exists)
- Fiscal-sponsorship terms, eligibility, and application steps (not in the source — deliberately not stated on the page yet)
- Custom domain: **thecitychurchproject.org** (GoDaddy). Launch sequence: set GoDaddy DNS first (A records for @ → 185.199.108.153 / .109.153 / .110.153 / .111.153, CNAME www → bc16.github.io), then add the custom domain in GitHub Pages settings (creates `CNAME`) and enable HTTPS. Do not push a `CNAME` file before DNS is set or the github.io address will redirect to a domain that doesn't resolve yet.

## Source

Content — mission, vision, the four What We Do pillars (Fiscal Sponsorship, Shared Kingdom Purpose, Supportive Services, Biblical Teaching), and founder Jamie Lindsay's bio — comes from the Website Content document provided for this project. Gold `#E9A664` is sampled from the logo itself.

Partner logos live on each project's own page only, with no role labels under them (Jamie's direction, Dec 15). The homepage Projects section is a teaser with a Learn More button per project — logos there would read as supporting every project, including ones those partners never agreed to.
