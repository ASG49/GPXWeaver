# Changelog

All notable changes to GPXWeaver, newest first. Each section is also the text of the matching GitHub Release.

## v7.3 (2026-12-28)
- Fixed: loading a GPX file that has no track points (for example a waypoints-only file) no longer erases the saved original of the track already on screen, so Restore Original keeps working. Contributed by tromperie-linyuqiao (PR #1).
- The default track color is now a cleaner bright blue (#00AAFF).
- The app is now published as `index.html` at the site root and links its manifest and touch icon, so "Add to Home Screen" shows the proper icon. Versioned HTML files are no longer kept in the repository; every version stays available through its release tag.

## v7.2 (2026-11-29)
- New: track color picker above Track Info with six colors (blue, lime, yellow, orange, pink, white) for better visibility on any map layer.

## v7.1 (2026-11-08)
- Fixed: both menu sliders (Gap Detection and Simplification) started with the thumb in the wrong position.

## v7.0 (2026-07-24)
- Critical fix: manual edits are no longer lost after re-simplification. `applySimplify()` now snapshots the current edited track before simplifying, and every manual edit keeps `originalTrackpoints` in sync. Restore Original returns the post-edit, pre-simplify state.

## v6.9 (2026-07-24)
- `<metadata><time>` uses the first trackpoint timestamp (original recording date), so GeoTracker sorts saved files correctly. Timestampless files fall back to the current date.

## v6.8 (2026-07-24)
- Smart chaining when joining: chronological for GeoTracker recordings, geometric for Google Maps routes.

## v6.7 (2026-07-23)
- Fixed `maxIncomingDist` initialization (`Infinity` to `-Infinity`) so geometric chaining finds the correct starting track.

## v6.6 (2026-07-23)
- Geometric nearest-neighbor track chaining replaces alphabetical ordering.

## v6.5 (2026-07-22)
- Gap Detection slider initialized correctly inside `DOMContentLoaded`; `accent-color` added to both sliders.

## v6.3 (2026-07-20)
- `cleanInnerXML()` strips redundant `xmlns` declarations from trkpt content; files load cleanly in all GPX applications.

## v6.2 (2026-07-19)
- All event listeners moved inside `DOMContentLoaded`.
- `<metadata>` block added to all saved GPX files; coordinate precision fixed at 6 decimal places.

## v6.0 (2026-07-15)
- GeoTracker `<geotracker:meta>` extensions parsed, preserved and interpolated.
- Major code audit: XSS sanitization, dead code removal, logic consistency.

## v5.99 - v5.95 (2026-07-15)
- Full `<trkpt>` content preserved, filename shown in the header, saves use the disk filename, toggle-only point visibility, security hardening.

## v5.94 (2026-06-24)
- Rectangle selection fixed on mobile (`changedTouches`).

## v5.87 (2026-06-18)
- Mobile controls: zoom top-left, points toggle top-right, scale bar bottom-right.
