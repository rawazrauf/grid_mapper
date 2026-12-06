# Grid Mapper

Satellite ML detection and OpenStreetMap topology auditing for finding and mapping missing electrical substations and high-voltage transmission towers in Iraq.

**Live Map:** https://rawazrauf.github.io/grid_mapper/

## Architecture (3 Stages)

1. **Stage 1 — Topology Auditor (`notebooks/01_grid_topology_audit.ipynb`)**
   Queries OpenStreetMap via Overpass to audit Iraq's transmission grid (`power=substation`, `power=plant`, `power=line`, `power=cable`, `power=tower`), flagging:
   - Domestic dangling `power=line` endpoints (with 1.5 km outgoing bearing rays pointing toward unmapped substations or continuing lines)
   - Unconnected `power=substation` sites (`> 200 m` from any mapped line/cable)
   - Missing-tower spans (`> 600 m` on main lines, excluding `line=bay`/`busbar`)
   - Schema and geometry QA issues (unclosed substation polygons, truncated voltages, `fixme=*`)
2. **Stage 2 — Self-Trained Substation Detector (`notebooks/02_substation_detector.ipynb`)** *(next)*
   Builds a YOLO26-OBB training set directly from Iraq's mapped outdoor `power=substation` polygons and Esri Zoom 16 imagery, then sweeps dangling-endpoint buffers and governorates to output `data/candidates/substations.geojson`.
3. **Stage 3 — Corridor Tower Tracker (`notebooks/03_corridor_tower_tracker.ipynb`)** *(planned)*
   Trains a Zoom 18–19 tower detector (lattice base + shadow) from Iraq's mapped 400 kV / 132 kV `power=tower` nodes and scans forward along dangling line corridors constrained by Iraqi span spacing.

## Review Map (`index.html`)

- **Esri Satellite + OpenInfraMap Power Overlay** (toggleable)
- **1-click JOSM Remote Control**, **iD Editor**, and **OpenInfraMap** deep links
- **Live OSM API v0.6 verification** inside every popup
- **Keyboard shortcuts:** `N` (next priority lead) · `Space` (peek imagery) · `B` (cycle basemap)
- Automatically displays `data/candidates/substations.geojson` and `data/candidates/towers.geojson` as soon as they are committed.

## Repository Structure

```text
grid_mapper/
├── index.html                          # GitHub Pages Leaflet review app
├── data/
│   ├── grid_audit.geojson              # Stage 1 topology & QA leads
│   ├── osm_substations.geojson         # Existing mapped OSM substation polygons
│   └── candidates/                     # Stage 2 & 3 ML candidate GeoJSONs
└── notebooks/
    └── 01_grid_topology_audit.ipynb    # Rebuilds Stage 1 GeoJSONs from live Overpass
```
