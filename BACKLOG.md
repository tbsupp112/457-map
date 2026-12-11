# 457 Property Visitor Map — Public acceptance ledger

This page tracks the owner checks that remain for the published map. Historical release notes are grouped below; detailed future planning stays in the private planning records.

## Open checks

- **Nearby parcels and historical imagery:** On phone and desktop, confirm the owner-only parcel layer remains off until selected, shows the approved county fields and respects other feature targets. Check all four Spring imagery years, switching between Satellite and Topographic, saved owner/visitor choices, and reset behavior.

- **Routes, deep links, popups, and photos:** On phone and desktop, open the route links from the home page and confirm the requested route or feature is framed on the first move. Check ordinary point and trail popups, long owner/co-owner names, the wider desktop reading width, the compact phone width, optional 4:3 point photos, and the separate Route details panel. Confirm popup actions remain usable after quick taps and photo loads or failures.

- **Map geometry and marker ordering:** On phone and desktop, confirm the parcel outline and terrain layers line up, contours appear with Topographic, and feature taps remain usable with overlays enabled. Pins must draw above the location dot, while its accuracy circle stays below map features; parcel interiors are interactive only when Nearby parcels is enabled.

- **Soil map-unit descriptions:** On phone and desktop, check the three practical titles and descriptions, identical BeE copy, and neutral fallback; no popup should show keys, survey codes, NRCS acronyms, or source footer. Confirm safe text rendering, no overflow, unchanged polygons and layer off/reset behavior.

- **Compass touch focus:** On a phone, confirm opening the compass by touch does not show a green focus ring; tapping empty space inside the rose minimizes it. With a keyboard, confirm the rose has a visible focus indicator and can be activated, dismissed with Escape, and returns focus appropriately.
- **Compact compass wind and panel fit:** On a phone, enable Show wind, minimize the compass, then open Weather and Legend; confirm the teal wind arrow stays visible and north-up while the facing arrow follows the phone. On a short screen, confirm scrolling an expanded panel does not zoom the map.

- **Owner local-area view:** On phone and desktop, confirm Local area shows Fourth Lake, Route 9N, and the nearby Hudson context; Property and reset return to the property framing. Keep the chosen basemap, imagery year, and enabled layers through both view actions; confirm Nearby parcels and Soil map units stay under the keyboard/touch accessible collapsed Surrounding area section.

- **Outdoor guidance tint:** In daylight, confirm the perimeter tint remains visible through a full turn, especially at 180°, and that the locked state and Reduce Motion setting remain clear while the guidance pill is readable.

- **Local fake-camera workflow:** Using only deliberately fake camera sites in owner mode, check site/camera selection, setting and replacing a map-tap bearing, append-only history, cancel paths, reset behavior, and JSON export with clipboard access allowed and blocked. Confirm visitor mode has no camera controls or data request. Never enter real camera-site coordinates.

## Completed — historical record

These dated entries describe past releases and are not instructions for current controls.

### 2026-11-24

- **Compass wind direction:** The owner reported that the compass wind-direction display works on their phone. This records that limited confirmation only; it does not establish performance on other sensor devices or confirm the separate outdoor guidance-tint check above.

### 2026-08-02 to 2026-08-03

- **Early map foundation:** The first published map included approximate parcel boundaries, user-initiated live location, aerial and topographic basemaps, and optional corner markers.
- **Owner-controlled release process:** Manual branch, review, rollback, and recovery instructions were established and are maintained in `PUBLISHING.md`.
