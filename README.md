# GPXWeaver

A web-based GPX track editor for simplifying, editing, splitting and joining GPS tracks. Made for cleaning up recorded tracks from apps like GeoTracker before sharing or analyzing.

**Live app: [asg49.github.io/GPXWeaver](https://asg49.github.io/GPXWeaver/)**

![Release](https://img.shields.io/github/v/release/ASG49/GPXWeaver?label=version) ![License](https://img.shields.io/badge/license-MIT-green)

Everything runs in your browser as a single HTML file. Your GPX files are processed locally and are never uploaded. Map tiles need an internet connection.

---

## Features

### Track simplification
- Douglas-Peucker point reduction at any level from 1 to 95 percent
- Restore Original returns the state before simplifying, including all manual edits
- Simplification always starts from the current edited track, so added, dragged or deleted points are never lost
- Tested with files from 100 to 500,000+ points (120 MB+ GPX)

### Editing
- Drag points (6-decimal precision), tap the line to add points with interpolated elevation, time, speed and course
- Long-press (2.6 s) a point to delete it; rectangle select to delete many points at once, on mobile and desktop
- Points are shown only on request ("Points ON/OFF"), so zooming stays fast at any scale
- Track color picker: six bright colors for good visibility on any map layer

### Splitting and joining
- Split mode: tap a point to divide a track and save the segments separately
- Select 2+ files to join them automatically in the right order:
  - GeoTracker recordings (with timestamps) are sorted chronologically
  - Google Maps routes (no timestamps) are chained by the proximity of their endpoints
- Gap Detection slider (10 m to 1,000 km) prevents stray connector lines between segments

### Maps
OpenStreetMap, OpenTopoMap, Google Terrain (default), Google Satellite, Google Hybrid, Esri World Imagery.

### File handling
- Saves use the real disk filename; edited files get an `_X` suffix (for example `MyHike_X.gpx`)
- Saved GPX is version 1.1 with a `<metadata>` block: the save filename and the original recording date from the first trackpoint
- All original `<trkpt>` data is preserved: elevation, time, speed, course, extensions
- GeoTracker `<geotracker:meta>` extensions are preserved and interpolated for added points

---

## Usage

1. **Load**: Menu (the three-bar icon) > Load GPX File, then pick one file, or several to join them
2. **View**: the track line appears immediately; switch the map layer top-right
3. **Show points**: "Points OFF" > "Points ON"
4. **Edit**: drag, tap to add, long-press to delete, or rectangle-select
5. **Simplify**: adjust the slider > Apply Simplification (edits are preserved)
6. **Save**: Menu > Save GPX

On a phone you can add it to your home screen from the browser menu.

---

## Technical notes

- Single HTML file: [Leaflet](https://leafletjs.com/) 1.9, Douglas-Peucker simplification, Haversine distances
- Input: GPX 1.0 and 1.1. Output: GPX 1.1, coordinates with 6 decimal places, namespaces declared at the root
- Output and track names are sanitized against XSS

## Changelog

See [CHANGELOG.md](CHANGELOG.md), or the [Releases](https://github.com/ASG49/GPXWeaver/releases) page. Every version is tagged, so older versions stay available there.

## License

MIT, see [LICENSE](LICENSE).

## Author

**Tony Gozdz** (c) 2026
