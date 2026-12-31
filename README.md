# NWS-SPATIAL: An Interactive Map of US Weather Alerts
The National Weather Service (NWS) provides weather warnings for all forecast zones in the US through their [website](https://www.weather.gov/). Unfortunately, the map that provides these warnings is not interactive, and it is difficult to glean important information from it. `nws-spatial` is a simple Leaflet map of current alerts for the contiguous US. The final product can be seen at [https://mt-climate-office.github.io/nws-spatial/](https://mt-climate-office.github.io/nws-spatial/).

# Usage

The map is a single static page, `docs/index.html`, served by GitHub Pages. There is nothing to install or build.

To preview it locally, serve the `docs` folder with any static web server (for example `npx serve docs`). Opening the file directly also works, except that OpenStreetMap blocks its background map tiles.

# How it works

Everything happens in the browser, in `docs/index.html`:

1. Active alerts come from the [NWS API](https://www.weather.gov/documentation/services-web-api) when the page loads, and again every five minutes.
2. County, forecast zone and fire weather zone shapes come from the [NWS map service](https://mapservices.weather.noaa.gov/static/rest/services/nws_reference_maps/nws_reference_map/MapServer). Only areas with an active alert are downloaded. (The NWS API only returns shapes one zone at a time.)
3. Colors, and which alert is shown where several overlap, follow the [official NWS table](https://www.weather.gov/help-map).
4. Clicking the map shows every alert for that location, with one tab per alert.

Marine zones, Alaska, Hawaii and the territories are not included. To cover fewer states, remove them from `STATES` in `docs/index.html`.
