# Country Info Card

Look up facts about a country: flag, capital, population and region.

**Live app:** https://peter8015.github.io/country-info-card/
**Report:** see `report.docx` in this repo.

## Screenshot

Searching for France:

![Country Info Card — searching for France](screenshot.png)

## How to use

1. Type a country name (e.g. `France`, `Japan`, `Brazil`) and click **Search**,
   or press Enter.
2. The card shows the flag, official name, capital, population, region,
   subregion and area.
3. If the name is not found, the page says so instead of showing a blank card:
   `Country not found: "…".
4. **Compare two countries:** type two names and click **Compare** — a table
   compares flag, capital, population, region and area, and names the country
   with the larger population.

## How it works

- One page only: `index.html` (HTML + CSS + JavaScript, no build step,
  no server, no sign-in, no database).
- Data: REST Countries API, `restcountries.com/v3.1/name/{name}`, no key.
- **Important, verified 2026-12-02:** the official v3.1 endpoint was retired
  in Oct 2026. It now answers HTTP 200 with
  `{"success": false, "…version has been deprecated…"}` instead of country
  data. The app therefore keeps working by falling back, inside the single
  API function, to a compatible v3.1 mirror and then to a bundled snapshot
  (`countries.json`, 250 countries, last v3.1 data). Population figures are
  from that last v3.1 release, not live figures — see the footer note on the page.

## Architecture 

All network access lives in **one function, `fetchCountry(name)`** in
`index.html`. The search UI and the compare UI never call `fetch()` themselves;
they only call `fetchCountry()` and get back the same normalized country shape.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `countries.json` | Bundled fallback snapshot (250 countries, v3.1 shape) |
| `screenshot.png` | Screenshot of the app, searching for France |
| `report.docx` | Short report: architecture diagram + Integrability (1–2 pages) |
| `README.md` | This file |

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

Note: opening `index.html` directly with `file://` works for the live API,
but the `countries.json` fallback needs to be served over HTTP.
