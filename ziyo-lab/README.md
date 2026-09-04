# Ziyo Lab — learning-center template

Demo site for a Tashkent learning center. Fictional center: the name, address, phone,
prices and teachers are placeholders that exist to show structure, and the footer says so
in both languages. Used two ways:

1. **Portfolio piece.** Send the live link on a cold call: "this is what a learning-center
   site looks like when we build it."
2. **Personalization base.** Copy the folder, swap the content for a real prospect, deploy,
   and send the link with their name on it. That version closes far better than the generic one.

## Personalizing for a prospect (target: 45 minutes)

Copy the folder, then do a find-and-replace pass through `index.html`:

| Find | Replace with |
| --- | --- |
| `Ziyo Lab` / `Ziyo&nbsp;Lab` | the center's real name |
| `+998901234567` (href) and `+998 90 123 45 67` (text) | their phone |
| `https://t.me/ziyolab_demo` | their Telegram (or `https://wa.me/998...`) |
| `Юнусабад, ул. Амира Темура 108` / `Yunusobod, Amir Temur ko'chasi 108` | their address, both languages |
| `https://2gis.uz/tashkent` | their 2GIS card URL |
| `https://instagram.com/` | their Instagram |
| `Пн–Сб 9:00–20:00` | their real hours |

Then edit by hand:

- **Course cards** (`<article class="item">`) — one per course they actually run. Six fits
  the grid cleanly; four or eight also work. Each card needs level tag, name, days per week,
  lesson length, group size, monthly price.
- **Schedule table** — their real group times. Use `—` where a slot does not exist.
- **Teachers** — real names and what each one actually teaches. Keep it descriptive; do not
  invent exam scores or years of experience.
- **`<title>` and `<meta name="description">`** — center name plus the two or three courses
  people search for.
- **Remove `<meta name="robots" content="noindex">`** when the site goes live for a paying
  client. It is there so demo copies do not get indexed.
- **Footer `.demo` lines** — delete both when the site is real. Leave them in on demo copies.

## Structure

Single self-contained `index.html`: fonts from Google Fonts, everything else inline. No build
step, no dependencies. Drop the folder on any static host.

RU/UZ switching is a `data-lang` attribute on `<html>`; text elements carry `data-ru` or
`data-uz` and CSS hides the inactive language. Every piece of visible copy needs both variants —
if you add a line in Russian, add the Uzbek one next to it or it will vanish in UZ mode.

`tokens.css` holds the colour, type, space and motion tokens as a portable system. The page
inlines the same tokens; keep the two in sync if you change the palette.

## Design record

Hallmark · genre editorial · macrostructure Catalogue · nav N6 newspaper masthead ·
footer Ft4 dense colophon · theme custom (light / roman-serif / cool-blue) ·
Literata + Golos Text · enrichment none, typography only.
