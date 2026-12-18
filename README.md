# MapLibre Cartography Portfolio — Anna Karavangela

Web map styles written directly in the **MapLibre GL style specification** (vector tiles, expressions, data-driven styling, 3D).

**Live:** https://YOUR-USERNAME.github.io/maplibre-cartography-portfolio/

| Map | What it shows |
|---|---|
| [Ville Rose](maps/ville-rose.html) | Original 2D style for Toulouse: palette, zoom hierarchy, label typography |
| [Ville Rose 3D](maps/relief-3d.html) | Same style with terrain, hillshade and height-coloured 3D buildings (Toulouse → Pyrenees) |

---

## Ville Rose — design notes

**Concept.** Toulouse is called *la Ville Rose* because of its pink brick. The palette builds on that: warm paper background, brick-pink buildings, terracotta motorways, and water is a deeper blue (#7FB3C8) so the Garonne and the Canal du Midi stand out clearly from the parks.

**Zoom hierarchy (what appears, what drops out)**

| Zoom | Shown | Design intent |
|---|---|---|
| 2–7 | Country labels, motorways, cities | Orientation only |
| 8–12 | Primary/secondary roads, towns, villages, rivers | Regional structure; city labels scale by `rank` |
| 13–14 | Minor roads, neighbourhoods, buildings fade in | Change from urban fabric to streets |
| 15+ | POI names (filtered by rank, more as you zoom), road names, paths | Street-level detail; country and town labels drop out |

Buildings fade in between zoom 13 and 14 (shortened from 14.5) so the blocks appear quickly once the street layout is readable, without hiding the streets at zoom 13.

City labels are 2px larger at every zoom so Toulouse and the main towns read first, while smaller places stay secondary.

**Techniques used**
- `interpolate` + `match` together: road widths scale exponentially with zoom **and** by road class in one expression
- Data-driven colour: building colour interpolated on `render_height`
- Zoom-dependent filters: POI density controlled with `["step", ["zoom"], ...]` on `rank`
- Label collision priority with `symbol-sort-key` (place rank, peak elevation)
- `format` expressions for two-line peak labels (name + elevation)
- Typography: Noto Sans Bold for cities, uppercase letter-spaced neighbourhoods, italic for water and natural features (a classic cartographic convention)
- Opacity ramps for smooth transitions instead of hard pop-in

**3D.** Raster DEM terrain with 1.3× exaggeration, a warm-toned hillshade under water and roads, and `fill-extrusion` buildings using `render_height` / `render_min_height`.

## AI in my workflow

<!-- TODO (Anna): rewrite this in your own words with concrete examples from your own iterations. -->
- I used an AI assistant to draft the initial expression scaffolding (e.g. nested `interpolate`/`match` for road widths).
- I reviewed the output against the style spec and validated it with `gl-style-validate` (also runs in CI on each push).
- Things I had to correct or decide myself: *(add examples, e.g. label collisions at z12, palette contrast on water labels, building fade-in zoom)*

## Run locally

```bash
npm install
npm run validate   # checks every style against the MapLibre style spec
npm run serve      # then open http://localhost:8080
```

## Data & credits
- Vector tiles: [OpenFreeMap](https://openfreemap.org), OpenMapTiles schema, © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
- Terrain: Mapzen / Tilezen Terrain Tiles (AWS Open Data)
- Rendering: [MapLibre GL JS](https://maplibre.org)

## Roadmap
- [ ] Custom icon sprite (SVG → sprite sheet) for POIs
- [ ] glTF landmark model (Capitole) via a three.js custom layer
- [ ] Dark variant of Ville Rose
- [ ] Second style: topographic map of Thessaloniki
