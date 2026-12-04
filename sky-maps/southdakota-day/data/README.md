# South Dakota sky maps, 1 December 2026 (day): the data

These are the files of the page <https://pless.github.io/contrail-tracks/sky-maps/southdakota-day/>.
Robert Pless, George Washington University. They are shared for discussion. Please do not redistribute the pictures.

## What the page shows

- 146 calibrated webcams in South Dakota look up at the sky: 145 cameras of the South Dakota Mesonet (South Dakota State University) and 1 KELOLAND webcam.
- The capture runs from 18:38 to 20:43 UTC, and the page has one map every 5 minutes (26 maps). The cameras send a new picture every 5 minutes.
- The aircraft move every minute (126 steps). Between two maps, the page shows the nearer map, with each aircraft at its own place (ADS-B) at that minute. So an aircraft can be up to 2.5 minutes ahead of or behind the clouds of its map. An airplane shape marks each aircraft and points where it flies. A short dashed tail behind it is its track over the last minute. The map puts all clouds and contrails at one height, so a contrail lies under its airplane only when the aircraft flies near that height. A higher contrail shows nearer to the camera that sees it, and a lower one farther away.
- Each map puts the sky on one level surface:
  - at 11 km, as assumed;
  - at 8.61 km, the height where the cameras agree best.
- Each point of a map comes from the camera that sees it most steeply. Each picture is divided by its camera's clear sky, so that clouds and contrails stand out.

## Files

| File | What it is |
|---|---|
| `index.html` | The page. All its numbers are also in `frames.json`. |
| `frames/HHMM.webp`, `frames/HHMM_true.webp` | The map at 11 km at HH:MM UTC: brightness against the camera's clear sky, and true colour. One pixel is one cell of 250 m, north is up. `frames.json` gives the corners (`extent_lon_lat`: west, east, south, north). |
| `frames/HHMM_layer.webp`, `frames/HHMM_layer_true.webp` | The same map at the best-fit height, 8.61 km. The corners are in `frames.json` under `layer.extent_lon_lat`. |
| `frames.json` | Each map's time, cameras, coverage and aircraft (positions and tails, line test, heading), and the borders and the camera sites. `layer` holds the height fit that the page draws. `steps` holds the slider's steps, one a minute: the map that each step shows (`k`) and, between maps, the aircraft (`ac`, and `lac` on the 8.61 km layer). Each map's own step is its `s`. An aircraft of a step: index in `planes`, altitude band, flight level, latitude, longitude, 1 when a camera of the map has it in view, heading (degrees from north), and its tail (its own places over the last minute) as latitude-longitude pairs, one every 15 s. |
| `planes/` | Close-ups of the aircraft in the camera pictures. `HEX_line.webp` is the best line test. |
| `sky.mp4`, `sky_layer.mp4` | The maps as movies, at 11 km and at 8.61 km, with one frame a minute. |
| `data/layer.json` | The height fit (see below). |
| `data/layer_band1-8.json`, `data/layer_el20.json` | The same fit with other settings, to test it: details of 1-8 km instead of 0.5-4 km (best height 8.97 km), and only views 20° or more above the horizon (8.82 km). These two keep the older rule of 2,000 km² of overlap. |
| `data/adsb_southdakota.jsonl.gz`, `.summary.json` | ADS-B positions in 41.0-47.5° N, 106.0-94.5° W, 17:40-20:55 UTC, 15,000 ft and higher, from the adsb.lol daily history (ODbL 1.0). Aircraft whose owners opted out of public display (PIA, LADD) are removed. |

## The height fit (`data/layer.json`)

The question: if all clouds lie on one level surface, which height makes the cameras agree best?

1. For each trial height from 2 to 15 km, every 250 m, each camera's picture goes onto that surface, on cells of 500 m.
2. The signal is the log of the picture's brightness over the camera's clear sky. Details of about 0.5 to 4 km stay; slow changes across the picture are removed.
3. Cameras within 1 km of each other count as one site (76 sites).
4. Where two or more sites see the same cell, each pair of sites adds the product of their values. The agreement `rho` is the correlation between sites over all such cells and maps.
5. A cloud at the true height H falls on the same cell for every site. At a trial height h, two sites B km apart put it B(1 − h/H) km apart, so `rho` peaks at H.
6. A height counts only where two or more sites see 5,000 km² or more of the surface: 4.75 km and up here. Below that, the sites see each other's sky only near their horizons.

Fields:

- `heights_km`: the trial heights.
- `rho`: the agreement over all maps together.
- `best_height_km`: the maximum of `rho`, refined by a parabola. The layer is fixed for the whole capture (a first pass).
- `maps[]`: one entry for each map, with:
  - `label`: the time;
  - `best_height_km` and `rho`: that map's own best height and curve;
  - `cells_2`: the cells that two or more sites see;
  - `pairs`: the site pairs counted.
- `band_km`, `cell_km`, `el_min`, `sun_min`, `min_overlap_km2`: the settings.

## The result

- The best fixed layer is at **8.61 km** (agreement 0.094; at 11 km it is 0.037).
- Each map's own best height is 7.9 to 8.7 km until 19:45 UTC. After that it is 8.6 to 10.4 km.
- For western South Dakota at 19 UTC, the ECMWF IFS forecast gives air at ice saturation at 250 hPa (10.4 km) and 82% at 300 hPa (9.2 km). It also gives 47% high cloud. The cameras see the cloud from below, so a layer at 8.6-9.0 km fits the base of that moist air.

## Limits

- The pictures of one map have release times within ±8 s of each other. But their real capture times are uncertain by up to about 2 minutes, because the cameras' delays are not measured. This blurs the agreement.
- A single layer is a simplification: the clouds can be at more than one height.
- The camera calibrations come from the worldscope camera records (release-2026-11-02).

Pictures: SD Mesonet (South Dakota State University) and KELOLAND webcams; please do not redistribute. Aircraft: adsb.lol daily history, ODbL 1.0.
