# BioMap — GBIF Biodiversity Viewer

Search any species by common or scientific name and see a world map of where it has
been recorded, powered entirely by the free [GBIF](https://www.gbif.org) API.

Single self-contained `index.html` — **no build step, no API key, no backend.**
Open the file in a browser or host it anywhere static (e.g. GitHub Pages).

## Features

- **Species search** — type a common name ("red fox") or scientific name
  ("Panthera leo"); results come from the GBIF Backbone Taxonomy with common names,
  rank, and taxonomic group.
- **Occurrence density map** — GBIF's tiled density service renders where the
  selected species has been observed, over a dark basemap.
- **Heatmap / Points** toggle and four color palettes (Fire, Purple–Yellow, Green,
  Viridis), plus an opacity slider.
- **Click to inspect** — click anywhere on the map to pull the actual GBIF records
  near that point (locality, date, basis of record, link to the record).
- **Shareable links** — the selected species is stored in the URL hash, so a
  reloaded or shared link reopens the same map.
- **Record count** for the selected species and deep links to its GBIF species and
  occurrence pages.

## Run it

Just open `index.html`:

```bash
# from Windows, double-click index.html, or:
explorer.exe index.html
```

Or serve it locally:

```bash
npx serve .        # or: python3 -m http.server 8000
```

## How it works

| Purpose | Endpoint |
|---|---|
| Species search | `GET /v1/species/search?datasetKey=<backbone>&q=…` |
| Restore by key | `GET /v1/species/{key}` |
| Record count | `GET /v1/occurrence/search?taxonKey=…&hasCoordinate=true&limit=0` |
| Nearby records (map click) | `GET /v1/occurrence/search?taxonKey=…&geoDistance=lat,lng,Nkm` |
| Density map tiles | `GET /v2/map/occurrence/density/{z}/{x}/{y}@1x.png?taxonKey=…&style=…` |

All GBIF endpoints are CORS-enabled and free. Please respect GBIF's
[terms of use](https://www.gbif.org/terms) and cite GBIF if you build on this.

## Attribution

- Occurrence data & tiles: [GBIF.org](https://www.gbif.org)
- Basemap: [CARTO](https://carto.com/attributions) / [OpenStreetMap](https://www.openstreetmap.org/copyright)
- Map library: [Leaflet](https://leafletjs.com)
