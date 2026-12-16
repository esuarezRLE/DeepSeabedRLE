# Deep-seabed RLE feasibility study: suggested pilot sites

Table and interactive map of the suggested pilot sites for the IUCN Deep-Seabed Red List of Ecosystems feasibility study.
The page only works through its web address (GitHub Pages), not by opening `index.html` from a folder.

## How to edit the sites (no code needed)

All sites are in **`sites.csv`**, one row per site. Open it in Excel, change it, save it as **CSV UTF-8**, and upload it to this repository (Add file > Upload files) to replace the old one. The page updates after a minute or two.

| Column | What to put |
|---|---|
| `section` | One of: `seamounts`, `chemosynthetic`, `abyssal`, `canyons`, `outside shortlist` |
| `efg` | Functional group code: `M3.1`, `M3.2`, `M3.3`, `M3.4`, `M3.5` or `M3.7` |
| `site` | Name of the proposed site |
| `data_available` | Free text |
| `expertise` | Free text: experts and data holders |
| `also_in_deck` | Optional extra note, shown in grey |
| `links` | `Label | https://address` and, for several links, separate them with `;` |
| `points` | `Label | latitude | longitude` in decimal degrees (south and west are negative). Several points: separate with `;`. Leave empty for a site with no location: it is listed as "Not on the map". Optional fourth part moves the label: `top`, `bottom` or `left` |

Example of `points`: `Louisville Ridge | -38.5 | -167.5; Lord Howe Rise | -30 | 162`

Sites are numbered automatically in the order of the rows, within the order of the sections. Rows with a mistake in `section`, `efg` or the coordinates are skipped, and the page says which rows.

## How to add a map layer for everyone

1. Export the layer as **GeoJSON in WGS84** (longitude/latitude) and keep it small (ideally under 2 MB; simplify it first if needed).
2. Upload the file to this repository, for example `canyons.geojson`.
3. Edit `layers.json` and add one entry per layer:

```json
[
  {"file": "canyons.geojson", "name": "South African canyons", "color": "#2F6FB5", "on": false}
]
```

`on` decides whether the layer is visible when the map opens. Several layers are separated by commas inside the square brackets. An empty list is `[]`.

Anyone can also test a layer for themselves only, with "Add a GeoJSON layer" on the page.

## Files

- `index.html`: the page (code). Normally no need to edit.
- `sites.csv`: the sites table. Edit this.
- `layers.json`: list of extra map layers. Edit this to add layers.
- `rle-logo.png`: logo.
- `land.json`, `eez.json`, `eezlines.json`, `apei.json`, `contracts.json`, `vents.json`, `seamounts.json`: built-in map data.

## Data sources

- Land: Natural Earth.
- National waters: Flanders Marine Institute (2023), Maritime Boundaries Geodatabase v12, https://www.marineregions.org/ (CC BY). Simplified for display; no legal value. Please get the original data from marineregions.org.
- Exploration contract areas and APEIs: International Seabed Authority.
- Vent fields: Beaulieu & Szafranski (2020), InterRidge Vents Database v3.4, https://doi.org/10.1594/PANGAEA.917894 (CC BY-NC-SA 4.0).
- Seamounts: Yesson et al. (2011), https://doi.org/10.1594/PANGAEA.757564 (CC BY 3.0).

Site positions are approximate and for discussion only.
