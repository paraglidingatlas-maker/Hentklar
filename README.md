# Hentklar

Website for Hentklar, a PC rental service in Oslo with same-day pickup at Økern. Hentklar is a service from Dataspesialisten AS.

The site is one static page with no build step and no dependencies.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole site: markup, styles and script in one file |
| `leievilkar.html`, `personvern.html` | Rental terms and privacy policy, linked from the footer |
| `sitemap.xml` | List of pages for search engines |
| `assets/` | Product photos, the tab icon, the home-screen icon and `lenis.min.js` (Lenis 1.3.29, smooth scrolling, self-hosted) |

## Run it

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

Any static host works (GitHub Pages, Netlify, Vercel, a plain web server).

## Change the range, prices and terms

Everything is at the top of the `<script>` block in `index.html`.

- `CATS`: the five categories, their text and photo.
- `PRODUCTS`: each product's name, specs and day price in NOK excluding VAT.
- `WEEK_FACTOR`: a week costs this many day rates (4).
- `MIN_DAYS`: shortest rental (3).
- `VOLUME_FROM` and `VOLUME_DISCOUNT`: 10 % off from five units.
- `CUTOFF_MIN`: order cut-off for same-day pickup (14:00, Oslo time).
- `EMAIL`: where the booking request is sent.

A new product also needs an `<option>` in the "Maskin" select in the booking form.

## Before launch

The page is a finished design with placeholder business data. These must be replaced first:

1. **Products and prices.** The range and prices are examples, not real stock.
2. **Photos.** The hero laptop (`assets/hero-laptop.webp`) is an AI-generated, unbranded laptop with the Hentklar logo added to the screen, not a machine in stock. The other product photos are borrowed manufacturer and third-party images, edited to show the Hentklar logo on the screens. Replace them with own photos or licensed images.
3. **Terms in the copy.** Opening hours, the 14:00 cut-off, three-day minimum, discounts, deletion confirmation and damage terms are assumptions.
4. **Pickup address.** Økernveien 145, 0580 Oslo (set 30 Nov 2026).
5. **Booking form.** "Send forespørsel" opens the visitor's email program with the request filled in. Swap this for a form backend or booking system when one exists.
6. **Legal pages.** The nine commercial terms in `leievilkar.html` (14-day invoice, prepayment for private customers, possible deposit, cancellation, late return, liability cap, ID at pickup, Norway only, twelve-month deletion) were approved by Dataspesialisten on 30 Nov 2026. A lawyer has not reviewed the pages.
7. **Search.** Canonical links, Open Graph URLs, `sitemap.xml` and the structured data in `index.html` all use the github.io address. Change them when hentklar.no goes live.
