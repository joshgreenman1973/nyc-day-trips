# New York City neighborhood day trips

New York is a city of villages. This is a planner for day trips *within* the city:
tell it where you live and it proposes other neighborhoods to visit across the
five boroughs, each with a short itinerary of where to eat, what to see and what
to do. There is also an "I'm feeling lucky" button that sends you somewhere at
random.

Interactive Leaflet map plus a planning panel. Static HTML, CSS and JavaScript —
no build step and no server. All content lives in one curated data file.

## Structure

- `docs/index.html` — the whole app (scoped under `.dt-root`)
- `docs/data/neighborhoods.json` — the curated dataset (77 neighborhoods, 375 places)
- `docs/METHODOLOGY.md` — sources, how the planner works and honest limitations

GitHub Pages serves from `/docs`.

## Credit

Neighborhood selection and character draw, among other sources, on
[The Neighborhoods Project](https://theneighborhoods.substack.com/) by
photographer Rob Stephenson, a project documenting every New York City
neighborhood. Full sources are in `docs/METHODOLOGY.md`.

## Running locally

The page fetches a JSON data file, so it needs to be served over HTTP (opening
the file directly will not work). From the project root:

```bash
cd docs && python3 -m http.server 8000
```

Then open http://localhost:8000.

## Editing the content

Add or change a neighborhood or highlight in `docs/data/neighborhoods.json`.
Each highlight is tagged `eat`, `culture`, `arts`, `architecture` or `outdoors`.
No rebuild needed — reload the page.

## Coverage

Manhattan 21 &middot; Brooklyn 21 &middot; Queens 16 &middot; Bronx 11 &middot; Staten Island 8
