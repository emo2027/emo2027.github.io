# EMO 2027 Conference Website

Official website for the 14th International Conference on Evolutionary Multi-Criterion Optimization (EMO 2027), hosted by the University of Exeter, UK.

**Live site:** <https://www.emo2027.org>

## Prerequisites

- **Ruby 3.3+** (recommended via Homebrew on macOS: `brew install ruby@3.3`)
- **Bundler** (`gem install bundler`)
- **Node.js** (optional, for CSS linting)

## Quick Start

1. **Clone the repository**

   ```bash
   git clone https://github.com/emo2027/emo2027.github.io.git
   cd emo2027.github.io
   ```

2. **Install dependencies**

   ```bash
   bundle install
   ```

3. **Run the local server**

   ```bash
   ./serve.sh
   ```

   Or manually:

   ```bash
   bundle exec jekyll serve
   ```

4. **View the site** at <http://localhost:4000>

## Project Structure

```
├── _config.yml          # Jekyll configuration
├── _data/               # Data files (YAML)
│   ├── conference.yml   # Core conference facts (dates, venue, contact, social)
│   ├── dates.yml        # Deadlines and countdown items
│   ├── navigation.yml   # Navigation menu structure
│   ├── organizers.yml   # Committee members
│   ├── programme_committee.tsv # Programme committee (reviewers)
│   ├── schedule.yml     # Programme schedule
│   ├── social_events.yml# Social events content
│   ├── sponsors.yml     # Sponsor information
│   └── topics.yml       # Call for Papers topics
├── _includes/           # Reusable HTML components
│   ├── header.html
│   ├── nav.html
│   ├── footer.html
│   ├── countdown.html
│   ├── event-jsonld.html
│   └── sponsors.html
├── _layouts/            # Page templates
│   ├── default.html     # Base layout
│   ├── page.html        # Standard page
│   └── program.html     # Programme page with schedule
├── assets/
│   ├── css/
│   │   └── style.css    # Main stylesheet
│   ├── ics/             # Calendar exports (Liquid templates)
│   ├── js/
│   │   ├── countdown.js # Countdown timers (AoE-aware)
│   │   ├── dark-mode.js # Theme toggle
│   │   ├── external-links.js # Opens external links in new tab
│   │   ├── schedule.js  # Programme filtering
│   │   ├── search.js    # Site search
│   │   └── vendor/      # Third-party libraries (lunr)
│   └── images/          # Logos, banner, etc.
├── pages/               # Content pages (Markdown)
│   ├── accommodation.md
│   ├── at-a-glance.md
│   ├── awards.md
│   ├── calls.md
│   ├── local-info.md
│   ├── organisers.md
│   ├── privacy.md
│   ├── programme.md
│   ├── registration.md
│   ├── social-events.md
│   └── venue.md
├── index.md             # Homepage
└── search.json          # Search index template
```

## Development

### Adding/Editing Pages

Pages are written in Markdown with YAML front matter:

```markdown
---
layout: page
title: Page Title
permalink: /page-url/
description: Brief description for SEO.
---

Page content here...
```

### Updating Navigation

Edit `_data/navigation.yml` to add or modify menu items. The footer "Contact" link is rendered from `site.data.conference.contact.email` using `type: contact_email`.

### Updating Important Dates

Edit `_data/dates.yml` to update conference deadlines shown on the homepage and used in the Calls/Registration/Awards pages. Each entry has a stable `id`, used as the ICS calendar UID and for lookups from pages. Keep the `id` unchanged when renaming an entry (e.g. "Paper Submission Deadline" to "Paper Submission Deadline (Extended)") so calendars people have already imported update in place rather than gaining a duplicate. Use flags:

- `include_in_countdown`: show on the homepage countdown
- `include_in_calls`: show in the Calls page
- `include_in_registration`: show in the Registration page
- `include_in_calendar`: include in the deadlines ICS file
- `aoe`: deadline is at 23:59 Anywhere on Earth; without it, the countdown runs to midnight UK time at the start of the date
- `timezone`: label shown after a non-AoE deadline's date (e.g. "UK time") on the homepage, Registration page and ICS file

### Updating Programme Schedule

Edit `_data/schedule.yml` to update the programme schedule. The programme page and social event dates pull from this file (via matching `id` fields).

**To re-enable the detailed schedule widget** (currently hidden):

1. In `pages/programme.md`, change `layout: page` back to `layout: program`
2. Remove the `{% comment %}` / `{% endcomment %}` block wrapping the "Detailed Schedule" section
3. Update or remove the notice box at the top of the page

### Updating Committee Members

Edit `_data/organizers.yml` to add or update committee members.

The programme committee is in `_data/programme_committee.tsv`, a tab-separated file with `Name` and `Institution` columns, as supplied by the Programme Chairs. The page shows it in file order, so keep it sorted by surname. The export spells some names without accents and has out-of-date affiliations for two people, so if you replace it with a new one, reapply the corrections: accents for Bäck, Binois, Branke, Duro, Gaspar-Cunha, Lárraga and Paquete, and current affiliations for Liefooghe and Qingfu Zhang (matching their organiser cards).

### Updating Conference Facts

Edit `_data/conference.yml` to update core facts (dates, venue, contact email, location, social links). These values are reused across pages, JSON-LD, the footer, and the ICS calendar export.

### Updating Call for Papers Topics

Edit `_data/topics.yml` to update the research topics shown on the Calls page.

### Updating Social Events

Edit `_data/social_events.yml` for the social events page. Event dates/times are taken from `_data/schedule.yml` via matching `id` fields.

### Search and External Links

- Site search uses `search.json` and a local Lunr build in `assets/js/vendor/`.
- External links are automatically opened in a new tab via `assets/js/external-links.js`.

### Styling

The site uses CSS custom properties (variables) defined in `assets/css/style.css`. Key variables:

```css
--color-primary: #003c3c; /* Exeter dark green */
--color-accent: #00a896; /* Exeter teal */
--color-bg: #ffffff; /* Background */
--color-text: #1c1b4b; /* Text colour */
```

Dark mode is supported via the `[data-theme="dark"]` selector.

## Linting

### Markdown

```bash
mdl pages/ index.md
```

Install: `gem install mdl`

### CSS

```bash
npx stylelint "assets/css/**/*.css"
```

## Building for Production

```bash
bundle exec jekyll build
```

The built site will be in the `_site/` directory.

## Calendar Exports (ICS)

The ICS files in `assets/ics/` are Liquid templates. They are rendered during the Jekyll build and pull data from `_data/conference.yml` and `_data/dates.yml`.

## Deployment

The site is automatically deployed to GitHub Pages when changes are pushed to the `main` branch.

### CloudFlare Proxy (CDN)

CloudFlare is configured in **proxied mode** (orange cloud) for all DNS records. This means CloudFlare terminates TLS and caches static assets at its edge, improving load times for visitors worldwide.

**Important notes:**

- SSL/TLS mode is set to **"Full"** (not "Full Strict"). Do not change this to "Full Strict" — see below.
- Because CloudFlare proxies traffic, GitHub Pages **cannot renew its Let's Encrypt certificate** (the ACME challenge never reaches GitHub). This is fine because:
  - CloudFlare serves its own Universal SSL certificate to visitors
  - "Full" mode does not validate the origin certificate, so an expired GitHub-side cert still works
- If you ever **disable CloudFlare proxy** (switch to grey cloud / DNS-only), GitHub Pages will need to issue a new certificate. There may be a brief period where HTTPS doesn't work until the cert is provisioned. Trigger a re-issue from the GitHub Pages settings if needed.
- If you change SSL mode to **"Full Strict"**, the site will break once the GitHub-side cert expires, because CloudFlare will reject the expired origin cert.

## Browser Support

The site supports all modern browsers and includes:

- Responsive design (mobile-first)
- Dark mode (respects system preference)
- Accessible navigation
- Print styles

## Outstanding Tasks

See [TODO.md](TODO.md) for a list of content and features that still need to be completed.

## Contributing

1. Create a feature branch
2. Make your changes
3. Run linters to check for issues
4. Test locally with `./serve.sh`
5. Submit a pull request

## Contact

- **General enquiries:** <emo2027@exeter.ac.uk> (maintained in `_data/conference.yml` → `contact.email`)
- **Website issues:** <g.de.ath@exeter.ac.uk>

## License

Content © 2026 EMO 2027 Organizing Committee. All rights reserved.
