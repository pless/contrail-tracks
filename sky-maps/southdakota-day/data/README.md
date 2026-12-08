# South Dakota sky maps, 1 December 2026 (day): the data

These are the files of the page <https://pless.github.io/contrail-tracks/sky-maps/southdakota-day/>.
Robert Pless, George Washington University. They are shared for discussion. Please do not redistribute the pictures.

## What the page shows

- 146 calibrated webcams in South Dakota look up at the sky: 145 cameras of the South Dakota Mesonet (South Dakota State University) and 1 KELOLAND webcam.
- The capture runs from 18:38 to 20:43 UTC, and the page has one map every 5 minutes (26 maps). The cameras send a new picture every 5 minutes.
- The aircraft move every minute (126 steps). Between two maps, the page shows the nearer map, with each aircraft at its own place (ADS-B) at that minute. So an aircraft can be up to 2.5 minutes ahead of or behind the clouds of its map. An airplane shape marks each aircraft and points where it flies. A short dashed tail behind it is its track over the last minute. The map puts all clouds and contrails at one height, so a contrail lies under its airplane only when the aircraft flies near that height. A higher contrail shows nearer to the camera that sees it, and a lower one farther away.
- **White lines with a dark edge** are contrails that the line test found (see the page's notes): 38 lines from 25 aircraft, in 20 of the 26 maps (added on 8 December 2026). Each is drawn at the height of its aircraft (ADS-B): 9.8 to 11.6 km (32,100 to 38,100 ft; median 10.6 km, FL348).
- Each map puts the sky on one level surface:
  - at 11 km, as assumed;
  - at 8.61 km, the height where the cameras agree best. The page opens on this one.
- A third choice of the switch (added on 6 December 2026) gives each tile of 50 × 50 km its own height in each map (see "Tiles of 50 km" below).
- Each point of a map comes from the camera that sees it most steeply. Each picture is divided by its camera's clear sky, so that clouds and contrails stand out.
- A menu puts a satellite picture over the map: GOES-East or GOES-West, in true colour, in the 1.37 µm cirrus band, as the difference of two infrared bands (10.3 − 12.3 µm), where thin ice cloud and contrails show bright, or in the 10.3 µm infrared (added on 8 December 2026). A slider blends from the camera map to the satellite picture. The satellite does not correct for height, so its clouds lie 13 to 21 km from the same clouds on the camera map (see below).
- Click a row of the aircraft list, and the page moves to that aircraft on the map: a ring and its name mark it, and a dotted line shows its whole track over the maps (added on 8 December 2026).

## Files

| File | What it is |
|---|---|
| `index.html` | The page. Since 8 December 2026 it loads its data from `frames.json`, and all the sky-map pages share one layout. |
| `frames/HHMM.webp`, `frames/HHMM_true.webp` | The map at 11 km at HH:MM UTC: brightness against the camera's clear sky, and true colour. One pixel is one cell of 250 m, north is up. `frames.json` gives the corners (`extent_lon_lat`: west, east, south, north). |
| `frames/HHMM_layer.webp`, `frames/HHMM_layer_true.webp` | The same map at the best-fit height, 8.61 km. The corners are in `frames.json` under `layer.extent_lon_lat`. |
| `frames/HHMM_tiles.webp`, `frames/HHMM_tiles_true.webp` | The same map with a height for each 50 km tile (the third choice), on the grid of the 11 km map. Hatched: 5 km cells where the cameras do not measure the tile's height. `frames.json` holds the tiles under `tiles`: their corners (`boxes`: south, west, north, east), each map's tile heights (`h`, km; null where no two sites overlap in the tile), and whether the cameras measure that height in a cell of the tile (`meas`). |
| `frames/<scan>_east_<kind>.webp`, `frames/<scan>_west_<kind>.webp` | The GOES-East (GOES-19) and GOES-West (GOES-18) scan nearest each map. `<scan>` is the scan start (UTC), and `<kind>` is `true` (true colour), `cirrus` (1.37 µm), `btd` (10.3 − 12.3 µm) or `ir` (10.3 µm). North up, 500 m a pixel, transparent where the satellite has no data. `frames.json` gives the corners under `goes.extent_lon_lat` and the picture of each map under `goes.files`. |
| `frames.json` | Each map's time, cameras, coverage and aircraft (positions and tails, line test, heading), and the borders and the camera sites. `layer` holds the height fit that the page draws. `ct` holds each map's contrail lines: aircraft, height (ft), the line as latitude-longitude pairs, the camera, the picture's time and the line test's z. `steps` holds the slider's steps, one a minute: the map that each step shows (`k`) and, between maps, the aircraft (`ac`, and `lac` on the 8.61 km layer). Each map's own step is its `s`. An aircraft of a step: index in `planes`, altitude band, flight level, latitude, longitude, 1 when a camera of the map has it in view, heading (degrees from north), and its tail (its own places over the last minute) as latitude-longitude pairs, one every 15 s. |
| `planes/` | Close-ups of the aircraft in the camera pictures. `HEX_line.webp` is the best line test. |
| `sky.mp4`, `sky_layer.mp4` | The maps as movies, at 11 km and at 8.61 km, with one frame a minute and the contrail lines. |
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

## Tiles of 50 km (added on 6 December 2026)

The third choice of the switch *Layer* gives each tile of 50 × 50 km its own height in each map. The page writes the height on each tile, in km.

- **Only what moves.** Before this fit, each picture loses its camera's mean of its pictures 10 to 20 minutes before or after it. So what stays in place, such as lit towns, ridges and glare, agrees at no height. With this, the best height for all maps together is 8.75 km (8.61 km for the whole pictures, the second choice).
- **The fit.** The plane sweep above keeps its sums for each 5 km cell. A tile's height is where its cells agree best, over its map and the 2 maps before and after it. A height counts for a map only where two or more sites see 100 km² or more of it. The fit pulls the tile's agreement at each height toward its map's: (area × the tile's agreement + 3,000 km² × the map's) / (area + 3,000 km²), with area the km² that two or more sites see in the tile. So a tile where the sites overlap little keeps a height near its map's best height.
- **Measured or not.** In a 5 km cell, the cameras measure the tile's height when two or more sites see 5 km² or more of the cell at that height in that map. The page hatches the cells where they do not. A faint number: they measure the tile's height in none of its cells in that map, so the height comes from the maps before and after, or from the map's best height. In the median map, the cameras measure the tile's height in 57% of the seen part of the state.
- **Scores.** The fit put the camera sites in 5 groups. It left out one group at a time, and measured that group's agreement with the other sites at the fitted heights. With the tiles it is 0.124; with one height for all maps, 0.107. The tiles do better in all 5 groups. Against the GOES-19 cloud-top heights (ACHA), the median difference is 2.0 km for the tiles and 2.3 km for one height.
- **Limits.** The tile heights are 4.25-15 km. 15 km is the top of the sweep, not a measurement (2 tile maps, in the north-west). The tiles' edges show as steps in the cirrus, and a low tile shows smaller camera views. One day is not enough to say that tiles are better in general.

## The satellite pictures

- **Source:** NOAA GOES-19 (GOES-East, over 75° W) and GOES-18 (GOES-West, over 137° W). These are ABI Level 1b radiances of the CONUS sector, one scan every 5 minutes, from NOAA's public archive on AWS (`noaa-goes19`, `noaa-goes18`).
- **Time:** each map shows the scan that reaches South Dakota nearest the map's time. A CONUS scan gets there about 30 s after it starts.
- **True colour:** bands 1 (0.47 µm), 2 (0.64 µm) and 3 (0.86 µm). Green is 0.45 × red + 0.1 × near infrared + 0.45 × blue. Each band is divided by the sine of the sun's elevation (0.1 at least), then raised to the power 1/2.2.
- **Cirrus band:** band 4 (1.37 µm), divided the same way. Black is 0 and white is 0.25 or more. Water vapour absorbs this band low in the air, so only high ice cloud shows.
- **10.3 − 12.3 µm:** the brightness temperature of band 13 minus that of band 15. Black is −1 K or less and white is 5 K or more. Thin ice cloud and contrails show bright.
- **10.3 µm infrared:** the brightness temperature of band 13. Black is 300 K or warmer and white is 210 K or colder. High cloud is cold, so it shows white. It needs no daylight.
- Pixels with a quality flag of 2 or 3 are left out (transparent).
- **No correction for height (parallax):** each pixel is drawn where the satellite's line of sight meets the ground (the WGS84 ellipsoid). So a cloud shows moved away from the satellite. Over the middle of the map (44.4° N, 100.3° W), GOES-East shows a cloud at 8.61 km about 13 km to the north-west, and a cloud at 11 km about 17 km away. GOES-West shows them about 17 and 21 km to the north-east. The same cloud therefore lies that far apart on the satellite picture and on the camera map.
- **Pixel size here:** GOES-East 0.6 × 0.9 km in the red band and 2.5 × 3.7 km in the infrared bands; GOES-West 0.8 × 1.1 km and 3.1 × 4.2 km. The pictures are resampled to 500 m (bilinear).
- **Coverage:** GOES-West's CONUS sector ends near 100° W at these latitudes, so its pictures cover only the western half of the map (49%).

## Limits

- The pictures of one map have release times within ±8 s of each other. But their real capture times are uncertain by up to about 2 minutes, because the cameras' delays are not measured. This blurs the agreement.
- A single layer is a simplification: the clouds can be at more than one height.
- The camera calibrations come from the worldscope camera records (release-2026-11-02).

Pictures: SD Mesonet (South Dakota State University) and KELOLAND webcams; please do not redistribute. Aircraft: adsb.lol daily history, ODbL 1.0. Satellite: NOAA GOES-19 and GOES-18 ABI, from NOAA's public archive.
