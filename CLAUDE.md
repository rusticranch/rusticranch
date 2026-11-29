# Rustic Ranch website: notes for Claude

This repo is the public website for **Rustic Ranch**, an event venue in a converted almond huller surrounded by almond orchards in Stanislaus County, California. It's served by GitHub Pages from the `main` branch root, with a custom domain set in `CNAME`.

## Current state (Nov 29, 2026)
- The live home page `index.html` is a temporary "Full site coming soon" page (one photo, `hero.jpg`).
- The full website is in `full-site.html`. It can be previewed at https://rusticranchvenue.com/full-site.html.
- To launch: finish the launch checklist below in `full-site.html`, then replace `index.html` with it (delete the coming-soon `index.html`, rename `full-site.html` to `index.html`).
- Everywhere this file says `index.html` for the full site, read `full-site.html` until launch.

## How the site is built
- One self-contained page: `index.html` (inline CSS and JS, Google Fonts only). Photos sit beside it as .jpg files and are referenced by relative path.
- Sections, in order: hero, stats strip, The Venue, The Bar, Events, Bloom Season, Gallery, Packages, Planner, Testimonials, FAQ, Inquire (quote form), footer.
- Placeholders are marked in the HTML with `class="ph"` (dashed orange boxes). Testimonials marked `class="sample"` are sample text, not real reviews.
- To publish a change: edit, commit to `main`, push. Pages redeploys in 1–2 minutes.
- Keep it one page and keep photos under ~800 KB each (resize to ~1600px on the long side).

## Facts the owners have confirmed
- Name: Rustic Ranch. Old almond huller converted to an open-sided covered pavilion with bistro lights throughout.
- Capacity: 700–800 guests (site says "up to 800"; confirm seated vs standing).
- Two built-in private restrooms, included.
- Custom-built modular bar.
- Can expand into the family's backyard for smaller side gatherings (ceremonies, private family space).
- Parking: on site, single file along crushed walnut shell orchard roads, escorted by security on golf carts.
- Deposit: 25% of the venue rental cost reserves the date.
- Past events: weddings, quinceañeras, birthday parties, anniversaries, work parties.
- Almond bloom (usually mid-February to early March) is a selling point: bloom photo sessions and bloom packages.

## Written as plausible copy, not yet confirmed by the owners
- "Trusses, tin roof and concrete floor are all original"
- Bar described as reclaimed wood with a live-edge top and under-lighting (the bar photo `bar.jpg` is a rendering; replace it with a real photo)
- Package names and contents (The Gathering / The Celebration / The Bloom); FAQ answer saying "from about 50 guests"
- "We reply within one business day"

## Launch checklist (do these before promoting the site)
1. Remove the orange ribbon at the top (`<div class="ribbon">…</div>`) and change the footer line "Sample concept site, not yet live."
2. Replace every `class="ph"` placeholder with real info: phone, email, address/map, coordinator name, photo and bio, social handles and links, pricing (or remove the price lines), vendor/alcohol policy, what's included, event end times, balance-due and cancellation policy.
3. Testimonials: replace the three `class="sample"` quotes with real ones (with permission), or delete the section. Never publish invented reviews as real.
4. Wire the quote form to a real inbox. The simplest route is a free Formspree form: set `<form action="https://formspree.io/f/XXXX" method="POST">`, give every field a `name`, and remove the demo `onsubmit` handler and the `.sent` demo note.
5. Social icons in the footer: set each `href` to the real profile URL, or remove unused ones.
6. Add real bloom-season photos to the Bloom section and remove its placeholder.
7. Remove `<meta name="robots" content="noindex, nofollow">` so Google can index the site.
8. Optional: add photos of real events in progress (get guests' OK for any close-up faces).
