# Country Info Card

Look up facts about a country: flag, capital, population and region.
Optional extra: compare two countries side by side.

**Live app:** https://peter8015.github.io/country-info-card/
**Report (Word doc, 1–2 pages):** see `report.docx` in this repo (also linked in the submission).

## Screenshot

Searching for France:

![Country Info Card — searching for France](screenshot.png)

## How to use

1. Type a country name (e.g. `France`, `Japan`, `Brazil`) and click **Search**,
   or press Enter, or click one of the Try chips.
2. The card shows the flag, official name, capital, population, region,
   subregion and area.
3. If the name is not found, the page says so instead of showing a blank card:
   `Country not found: "…". Please check the spelling and try again.`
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

## Architecture — Integrability

All network access lives in **one function, `fetchCountry(name)`** in
`index.html`. The search UI and the compare UI never call `fetch()` themselves;
they only call `fetchCountry()` and get back the same normalized country shape.

That is the quality attribute for this project: **integrability**.
Changing the data source — for example, moving to REST Countries v5
(which needs an API key) or to a different country API — means changing
only `fetchCountry()`; the search, compare and rendering code does not change.
The full explanation, with an architecture diagram and a worked example,
is in the short report (`report.docx`).

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `countries.json` | Bundled fallback snapshot (250 countries, v3.1 shape) |
| `screenshot.png` | Screenshot of the app, searching for France |
| `report.docx` | Short report: architecture diagram + Integrability (1–2 pages) |
| `README.md` | This file |

## Tools / AI used

- REST Countries API (v3.1, no key) and a compatible v3.1 mirror; flag images
  from flagcdn.com (URLs supplied by the API).
- Muse (Meta AI assistant) helped write the code, README and report;
  I checked the API behaviour live on 2026-12-02, tested the search /
  not-found / compare flows, and can explain the code.
- GitHub Pages for free hosting.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

Note: opening `index.html` directly with `file://` works for the live API,
but the `countries.json` fallback needs to be served over HTTP.
