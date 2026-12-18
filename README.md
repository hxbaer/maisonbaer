# Maison Baer

Website for Maison Baer, a private dinner club in Zürich.

Live (GitHub Pages): https://www.maisonbaer.ch/

## Files

- `index.html`: The Club (home page): headline, table photo, red ticker, club, history and membership teasers.
- `history.html`: History (name, arms, why the club exists). `house.html` forwards there.
- `membership.html`: Membership (introduction by two guests, request form via FormSubmit; `/membership.html#request` opens the form directly).
- `legal.html`: Legal Notice in English.
- `404.html`: page shown for addresses that do not exist.
- `_includes/head.html`: shared fonts, colours (cream, ink, cherry red) and header/footer styles.
- `img/`: coat of arms and photos from Unsplash, used under the Unsplash License.
- `og.jpg`: preview image for shared links (1200 × 630).

## Editing (Pages CMS)

Texts, images and SEO fields live in `_data/` (`club.yml`, `history.yml`, `membership.yml`, `site.yml`, `notfound.yml`, `legal.yml`) and are edited in Pages CMS: https://app.pagescms.org (sign in with GitHub, choose this repository). The fields are defined in `.pages.yml`. GitHub Pages builds the HTML pages with Jekyll; design and layout stay in the `.html` files.

## Notes

- Fonts: Instrument Serif and Inter Tight, self-hosted in `fonts/` (latin subset, from Fontsource; SIL Open Font License). No requests go to Google.
