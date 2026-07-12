# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Fextralife-style interactive game map system built as static HTML/JS with no build step. Three separate pages serve distinct roles:

- **`index.html`** — Hardcoded production map. Pixel coordinates and marker data are embedded directly in JS arrays. Do not refactor this to load from JSON; it is intentionally kept as a self-contained reference.
- **`editor.html`** — Visual marker editor. Loads a base map image and optionally an existing `markers.json`, then lets the user place/delete typed markers interactively and export to JSON.
- **`map.html`** — JSON-driven map template. Loads a `markers.json` via a file picker, then prompts for the base map image. Builds all markers and the filter panel dynamically from the JSON.

## Running Locally

All three pages open directly in the browser via `file://` — no HTTP server needed. Each page was deliberately designed to avoid `fetch()`:

- `index.html` — fully self-contained, no external requests
- `editor.html` — uses `FileReader` and `URL.createObjectURL()` for all file access
- `map.html` — uses `<input type="file">` pickers for both the JSON and the base map image

Pixel scanning (finding colored marker pixels in a map image) uses Pillow via `uv`:

```
uv run --with pillow python -c "..."
```

## Architecture

### Coordinate System

All three pages use Leaflet with `CRS.Simple` (no geographic projection). The map image is displayed with `L.imageOverlay` on bounds `[[0,0],[MAP_H,MAP_W]]`.

Conversion between image pixels and Leaflet lat/lng:
- **Image → Leaflet:** `latlng = [MAP_H - imgY, imgX]`
- **Leaflet → Image:** `imgX = lng`, `imgY = MAP_H - lat`

The Y-axis is flipped because Leaflet's CRS.Simple has `[0,0]` at bottom-left, while image pixels have `[0,0]` at top-left.

### Marker Data Format (`markers.json`)

```json
{
  "basemap": { "filename": "MapOne.png", "width": 1000, "height": 1000 },
  "types": [
    { "id": "abc123", "name": "Chest", "color": "#f0c040", "iconUrl": null, "popupUrl": null }
  ],
  "markers": [
    { "id": "def456", "typeId": "abc123", "imgX": 452, "imgY": 61 }
  ]
}
```

- `iconUrl` and `popupUrl` are base64 data URLs (from file uploads in the editor) or `null`.
- `basemap.filename` is stored for reference only — `map.html` prompts the user to re-select the actual image file since arbitrary file paths cannot be accessed via `file://`.

### `index.html` — Hardcoded Map

Marker pixel positions were found by scanning `MapOne.png` with a Pillow script (detecting colored single pixels: yellow = chests, red = traps, orange = doors). These coordinates are hardcoded as JS arrays. Each category has its own `L.layerGroup()` for the filter panel toggles.

### `editor.html` — Editor

- Opens with a startup overlay requiring a base map image pick and optional JSON load.
- On `map.click`, places a marker of the active type at the clicked pixel coordinate.
- Marker icons are colored dots (`L.divIcon`). Types store optional uploaded icon/popup images as base64 data URLs in memory.
- No localStorage — all persistence is through JSON export.
- Export uses `showSaveFilePicker()` (Chrome/Edge) with a fallback auto-download for Firefox.

### `map.html` — Template

- Two-step file load: pick `markers.json` first, then pick the base map image.
- `buildMap()` is called once with parsed JSON + a blob object URL for the image.
- Icons use the type's `iconUrl` (base64) if present, otherwise render a colored dot.
- Filter panel rows are built dynamically from the `types` array.

## Assets

Map marker icons live in `Images/`. Each marker type has both a `.png` (pixel art, used as the map icon in `index.html`) and an `.svg` (used as the popup image). SVGs from game-icons.net require CC BY 3.0 attribution, already included via `map.attributionControl.addAttribution()` in all three pages.

When adding new marker types to `index.html`, scan the map image for the relevant pixel color, then add a CSS class for the icon, a `L.divIcon`, a `L.layerGroup`, and a filter panel row — following the existing chest/trap/door pattern.
