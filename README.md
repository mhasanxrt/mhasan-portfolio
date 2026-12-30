# Mohammad Hasan — Personal Portfolio Website

A clean, static academic and clinical portfolio website adapted from [Jon Barron's website template](https://github.com/jonbarron/jonbarron.github.io).

## Files

- `index.html` — All page content (bio, links, publications, experience, talks, service, teaching, honors).
- `stylesheet.css` — Layout, typography (`Lato`), colors, and responsive styling.
- `images/avatar-placeholder.svg` — Temporary circular portrait placeholder.
- `server.js` & `package.json` — Minimal zero-dependency Node.js static file server.

## How to Edit

1. **Update your bio or links:** Open `index.html` and edit the `<!-- SECTION: BIO & PROFILE LINKS -->` block.
2. **Replace the profile photo:** Add your photo to `images/` (e.g., `images/photo.jpg`) and change `src="images/avatar-placeholder.svg"` in `index.html` to `src="images/photo.jpg"`.
3. **Add a new publication:** Copy any `<article class="paper">...</article>` block in `index.html`, update the venue/year/title/authors/links, and add `highlighted` to the class (`class="paper highlighted"`) if you want it highlighted in yellow.
4. **Run locally:** `npm start` (opens on `http://localhost:8080`).

## Credit

Design and layout adapted from [Jon Barron](https://jonbarron.info/) ([jonbarron/jonbarron.github.io](https://github.com/jonbarron/jonbarron.github.io)).
