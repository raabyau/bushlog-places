# Bushlog places

The places data Bushlog downloads: the parks (and, in Australia, the localities) that
walks are found to pass through. Each release holds:

- **`packs.json`**: the list of packs, read by the app from
  `https://github.com/raabyau/bushlog-places/releases/latest/download/packs.json`;
- **`<area>.blpk.gz`**: one pack per country, or per state or province where a country's pack
  would be large (the USA), gzipped;
- **`<country>.parquet`**: the same places as GeoParquet (WGS 84), the open copy of the data.

The app downloads only the packs for the countries and states its walks are in.

## Sources and licences

**Every country except Australia** is built from OpenStreetMap, © OpenStreetMap contributors,
available under the [Open Database Licence (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
These packs and their GeoParquet copies are derived databases of OpenStreetMap and are
published under the same licence. Parks are national parks, nature reserves and protected
areas of OpenStreetMap's `protect_class` 1–6 or with no class, and of other classes when
titled as a park, wilderness or forest; never landscape protection areas, water-protection
zones or wildlife quiet zones. Names are as OpenStreetMap gives them, in the local language,
with the kind of park added where the name doesn't say it.

**Australia** (`iso-AU`) is built from:

- the Collaborative Australian Protected Areas Database (CAPAD) 2024, Commonwealth of
  Australia 2025, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/);
- Suburbs and Localities, Australian Bureau of Statistics,
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/);
- named state forests and forest reserves from OpenStreetMap, © OpenStreetMap contributors,
  ODbL 1.0.

## Releases

| Release | OpenStreetMap data | Notes |
| --- | --- | --- |
| `places-2026-12` | planet of 30 November 2026 | First release: every country's parks; Australia as of `2026-11` |
