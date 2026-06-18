# TODO: Ambulance Tracking Simulation Enhancement

## Steps to Complete

- [x] Add Leaflet CSS and JS to templates/base.html for OpenStreetMap integration
- [x] Update database schema (added lat/lng to ambulances table)
- [ ] Update static/js/app.js to initialize interactive map in track.html, add ambulance marker, and update position from /api/track API (now returning lat/lng)
- [ ] Modify app.py: Enhance /api/track endpoint to return latitude and longitude; add simulation logic to update ambulance locations over time towards destination using Zimbabwe coordinates (e.g., Harare: -17.8252, 31.0335; Bulawayo: -20.1325, 28.6266)
- [ ] Add robustness: Implement background simulation updates (using threading for periodic location changes), error handling for API calls, and support for multiple bookings
- [ ] Test the tracking page with map visualization and verify convincing simulation updates
