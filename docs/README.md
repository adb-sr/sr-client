# Web page for the SR service

A page in front of the SR service, served by GitHub Pages from this folder at
https://adb-sr.github.io/sr-client/. It does in the browser what the Python client does: connect with an
API key (`srk_…`), estimate (free), submit, follow the job, compare Sentinel-2 / stage 1 / stage 2, show the
warnings and the validity mask, and download the files. Plain HTML, CSS and JavaScript: no build step.

| File | What it is |
|---|---|
| `index.html` | The page |
| `app.js`, `app.css` | The service console: form, price check, viewer, quality, inputs, files, "My images" |
| `areas.js` | Ready-made areas with the exact `area_around` boxes of the notebooks, so the service returns the image it already made (free) |
| `config.js` | `SR_SERVICE` (the service address) and `REPO` |
| `site.js`, `site.css` | Icons, helpers and the shared look |
| `vendor/` | Leaflet 1.9.4 (map) and geotiff.js (reads Sentinel-2 COGs and the result GeoTIFFs) |

## How it talks to the service

- The key is sent as `Authorization: Bearer <key>` and kept in the browser's local storage (under the
  service address), until the user chooses "Disconnect". A refused key (401) disconnects with a message.
- The service must allow the page's origin (CORS). It currently answers `Access-Control-Allow-Origin: *`.
- Stage 1 and stage 2 pictures are the service's preview PNGs. The Sentinel-2 inputs and the small
  pictures in the price check are read from the public Sentinel-2 L2A archive on AWS
  (`sentinel-cogs.s3.us-west-2.amazonaws.com`). The validity mask, the list of images used and
  `lr_reference.tif` are read from the file store when its CORS rule allows this site, otherwise through
  `GET /v1/jobs/<id>/files/<name>`; when neither works, the page falls back and says so (with a Colab
  snippet when the network blocks the file store).
- For local tests, `?api=http://localhost:PORT` points the page at a stand-in service. Only local
  addresses are accepted, so a link can never send somebody's key to another server.

Serve it locally with `python3 -m http.server -d docs 8821` and open http://127.0.0.1:8821/.
