# Mirthal Kombat

A static Mortal Kombat-style ladder of famous people who have died. It has no build step:
`index.html` reads `data.js` (`window.LADDER_DATA.portraits`: `url`, `name`, `date`, `source`)
and sorts entries by date, so the newest death sits right under the "?" at the top. The
original spec is in `docs/idea.md`.

## Adding a person

1. **Confirm the death and its exact date** from reliable news sources (wire services, major
   outlets or an official statement), not from memory. Death hoaxes are common.
2. **Pick a photo from the last ~10 years of their life** (rule set 2026-12-02). An old photo,
   like a 1960s film still, doesn't read as "recently passed". Wikimedia Commons is the first
   place to look: `Category:<Name> by year` subcategories give the photo's year. Prefer a
   close, front-facing face; the portrait frame is a tall rectangle.
3. **Download the photo into `assets/portraits/<name-slug>.<ext>`** (about 500px wide; avoid
   multi-MB originals). Never hotlink: Google thumbnails and news-site URLs break, and
   Wikimedia rate-limits clients without a descriptive User-Agent.
4. **Add the entry to `data.js`**: `url` is the local file, `name`, `date` (`YYYY-MM-DD`), and
   `source` is the original image URL. Where it goes in the list doesn't matter.

## Publishing

`origin` is `github.com/adrian-smitto/MirthalKombat` (public), branch `main`. GitHub Pages is
not enabled (checked 2026-12-02), and where the site is actually hosted isn't recorded yet.
