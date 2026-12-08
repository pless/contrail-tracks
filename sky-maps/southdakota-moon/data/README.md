# South Dakota sky maps by moonlight, 2 December 2026: the data

These are the files of the page <https://pless.github.io/contrail-tracks/sky-maps/southdakota-moon/>.
Robert Pless, George Washington University. They are shared for discussion. Please do not redistribute the pictures.

## What the page shows

- The same 146 calibrated webcams as the day page look up at the night sky after moonrise. They are 145 cameras of the South Dakota Mesonet (South Dakota State University) and 1 KELOLAND webcam.
- The moon is 39% full, waning, and climbs to about 42°. The capture runs from 07:33 to 12:33 UTC, and the page has one map every 5 minutes (61 maps). The end of the capture is in nautical twilight.
- Each map puts the sky on one level surface:
  - at 11 km, as assumed;
  - at 10.74 km, the height where the cameras agree best. The page opens on this one (since 8 December 2026; before, it opened on 11 km).
- A third choice of the switch (added on 6 December 2026) gives each tile of 50 × 50 km its own height in each map (see "Tiles of 50 km" below).
- Each point comes from the camera that sees it most steeply, 25° or more from the moon. Each picture is divided by its camera's clear sky (the 25th percentile over the night). The true-colour maps are brightened 3 times.
- A menu puts a satellite picture over the map, from GOES-East or GOES-West (added on 4 December 2026). It shows the 10.3 µm infrared, where cold high cloud shows white, or the difference of two infrared bands (10.3 − 12.3 µm), where thin ice cloud and contrails show bright. Both work at night. A slider blends the picture with the camera map.
- The aircraft move every minute (301 steps; added on 4 December 2026). Between two maps, the page shows the nearer map, with each aircraft at its own place (ADS-B) at that minute. So an aircraft can be up to 2.5 minutes ahead of or behind the clouds of its map. An airplane shape marks each aircraft and points where it flies. A short dashed tail behind it is its track over the last minute. A faint airplane: no camera of the map has it in view.
- Click a row of the aircraft list, and the page moves to that aircraft on the map: a ring and its name mark it, and a dotted line shows its whole track over the maps (added on 8 December 2026).

## Stars

Stars are very far away, so two camera sites never see a star at the same point of a cloud layer. For the maps and the height fit, the stars are only noise.

Each picture goes through two steps before it is used:

1. The largest of 8 grey openings with lines of 11 px, one every 22.5°. A star is shorter than every line and goes. A contrail or a cloud edge keeps the line that lies along it.
2. A Gaussian blur of 4 px, which removes noise. The earlier night maps used this blur alone.

Six filters were compared (code: `stereo/stars.py` of the project).

**On 150 random pictures** (5,445 catalogue stars of V 4 or brighter, 15° or more up, on sky, and 12 levels or more above their surroundings):

| Filter | Star contrast left (median) | Stars still 12 levels or more | Fine detail kept |
|---|---|---|---|
| none | 1.00 | 100% | 1.00 |
| blur 4 px | 0.12 | 14% | 0.04 |
| median 5 px | 0.33 | 35% | 0.24 |
| open (7 px disk) | 0.14 | 6% | 0.28 |
| lineopen (11 px lines) | 0.24 | 13% | 0.47 |
| catalog (Yale BSC5 to V 5.5 and the planets, placed with the camera model) | 0.07 | 2% | 0.94 |

- The catalogue test favours `catalog`, which uses the same star positions.
- "Fine detail" is the variance of the luminance less its 8 px blur, away from the stars, after the filter over before. It holds cloud texture and noise together.
- The night pictures are noisier than they are starry: a detector of bright points finds about 32,000 points per picture with no filter.

**In the height fit** (31 maps, heights 3-15 km every 500 m; files `layer_*_cmp.json`):

| Filter | Best fixed layer | Agreement at best |
|---|---|---|
| open | 10.73 km | 0.032 |
| none | 10.75 km | 0.034 |
| catalog | 10.75 km | 0.035 |
| median | 10.76 km | 0.037 |
| lineopen | 10.76 km | 0.037 |
| blur 4 px | 10.79 km | 0.040 |
| catalog + blur 4 px | 10.79 km | 0.041 |
| lineopen + blur 4 px | 10.79 km | 0.042 |

No filter moves the height. Lineopen with the blur gives the best agreement, so the page uses it.

## The height fit (`data/layer_lineopen.json`)

The method is the same as by day (see the day page's `data/README.md`):

- trial heights from 2 to 15 km, every 250 m;
- the brightness over the camera's clear sky, band-passed at 0.5-4 km;
- the correlation between camera sites (76 sites) where two or more sites see the same cell;
- only heights where two or more sites see 5,000 km² or more (4.5 km and up at night).

The fields are the same as by day. In addition, `stars` and `smooth_px` give the star filter and the blur.

## The result

- The best fixed layer is at **10.74 km** (agreement 0.042; 0.041 at 11 km).
- Each map's own best height falls into two groups:
  - 34 maps at 10.1-11.0 km: most of 08:13-10:53 UTC, and 11:48-12:13;
  - 25 maps at 4.5-6.9 km: at moonrise (07:33-08:08), and most of 10:43-11:43 and 12:18-12:33;
  - 2 maps at 8.3 km.
- The ECMWF IFS forecast for 07-13 UTC has humid air at 250-200 hPa (10.4-11.8 km) with 52-100% high cloud. In the west it also has humid air at 500 hPa (5.6 km), with up to 22% mid cloud.
- So the night has two cloud layers. One fixed layer finds the upper one. The lower one is near the bottom of the heights that this network can test.

## Tiles of 50 km (added on 6 December 2026)

The third choice of the switch *Layer* gives each tile of 50 × 50 km its own height in each map. The page writes the height on each tile, in km.

- **Only what moves.** Before this fit, each picture loses its camera's mean of its pictures 10 to 20 minutes before or after it. So what stays in place, such as lit towns, ridges and glare, agrees at no height. With this, the best height for all maps together is 10.75 km (10.74 km for the whole pictures, the second choice).
- **The fit.** The same plane sweep keeps its sums for each 5 km cell. A tile's height is where its cells agree best, over its map and the 2 maps before and after it. A height counts for a map only where two or more sites see 100 km² or more of it. The fit pulls the tile's agreement at each height toward its map's: (area × the tile's agreement + 3,000 km² × the map's) / (area + 3,000 km²), with area the km² that two or more sites see in the tile. So a tile where the sites overlap little keeps a height near its map's best height.
- **Measured or not.** In a 5 km cell, the cameras measure the tile's height when two or more sites see 5 km² or more of the cell at that height in that map. The page hatches the cells where they do not. A faint number: they measure the tile's height in none of its cells in that map, so the height comes from the maps before and after, or from the map's best height. In the median map, the cameras measure the tile's height in 60% of the seen part of the state.
- **Scores.** The fit put the camera sites in 5 groups. It left out one group at a time, and measured that group's agreement with the other sites at the fitted heights. With the tiles it is 0.072; with one height for all maps, 0.041. The tiles do better in all 5 groups. But against the GOES-19 cloud-top heights (ACHA), the median difference is 2.3 km for the tiles and 0.8 km for one height. So the two checks disagree.
- **Two layers?** Many tiles sit at 5.5-6.5 km (1,164 of the 7,615 tile labels), for example 71 of the 128 tiles at 12:03 UTC, across the whole map. Each map's own best height was 4.5-6.9 km in 25 maps (see "The result"), and the forecast has humid air at 5.6 km in the west. So the tiles may show the lower of the two layers, under the cirrus whose tops GOES gives. This is not tested.
- **Limits.** The tile heights are 3.25-15 km. 15 km is the top of the sweep, not a measurement (38 of 7,615 tile labels, 35 of them in tiles at the edge of the maps). The tiles' edges show as steps, and a low tile shows smaller camera views.

## The aircraft

- **Source:** the adsb.lol daily history of 2 December 2026 (release `v2026.12.02-planes-readsb-prod-0`, ODbL 1.0). It has 307 aircraft at 15,000 ft and higher in 41.0-47.5° N, 106.0-94.5° W, from 06:30 to 13:30 UTC. 112 of them crossed the maps, 5 to 17 on a map (10 in the median map). About a third of them are cargo flights.
- Aircraft whose owners opted out of public display (PIA, LADD) are removed.
- **Wind** (for the line test and the close-ups): the median report of nearby aircraft for 47% of the points (335 reports from 52 aircraft), else the ECMWF IFS forecast (51%), else reports from farther away (1%).
- **Line test:** by night it leaves out views within 25° of the moon, as the maps do. It tested 89 aircraft and found no contrail: a line counts from z 15, and the best z is 13.8. So the page has no contrail lines.
- But the close-ups show some contrails by moonlight. For example: FDX5230 at 10:08 UTC (Gettysburg W cam 2, z 13.2) and UPS982 at 11:13 UTC (Antelope cam 2, z 11.0). The same contrail probably gives a lower z by night, because the night pictures are noisier and a moonlit contrail is faint.
- In one close-up (VIR24M at 09:23 UTC, Wessington cam 2), a bright point lies at the head of the contrail. It is probably the aircraft's own lights.

## The satellite pictures

- **Source:** NOAA GOES-19 (GOES-East, over 75° W) and GOES-18 (GOES-West, over 137° W). These are ABI Level 1b radiances of the CONUS sector, one scan every 5 minutes, from NOAA's public archive on AWS (`noaa-goes19`, `noaa-goes18`).
- **Bands:** only the infrared bands 13 (10.3 µm) and 15 (12.3 µm). The visible bands show nothing at night.
- **Time:** each map shows the scan nearest the map's time. A CONUS scan reaches these latitudes about 30 s after it starts.
- **10.3 µm infrared:** the brightness temperature of band 13. Black is 300 K or warmer and white is 210 K or colder. High cloud is cold, so it shows white. The ground is cold on a December night too, so it shows grey.
- **10.3 − 12.3 µm:** the brightness temperature of band 13 minus that of band 15. Black is −1 K or less and white is 5 K or more. Thin ice cloud and contrails show bright.
- Pixels with a quality flag of 2 or 3 are left out (transparent).
- **No correction for height (parallax):** each pixel is drawn where the satellite's line of sight meets the ground (the WGS84 ellipsoid). So a cloud shows moved away from the satellite. Over the middle of the map, GOES-East shows a cloud 10.74 km up about 17 km to the north-west, and GOES-West about 21 km to the north-east.
- **Pixel size here:** GOES-East 2.5 × 3.7 km, GOES-West 3.1 × 4.2 km. The pictures are resampled to 500 m (bilinear).
- **Coverage:** GOES-West's CONUS sector ends near 100° W at these latitudes, so its pictures cover only the western part of the map (49%).

What they show, at a first look:

- At 09:00 UTC, the 10.3 µm picture has bands of high cloud over southern South Dakota. The 10.3 − 12.3 µm picture also has several long, straight lines over the north-east of the state, which look like contrails.
- By 12:00 UTC, a wide band of cirrus crosses the middle of the state. The camera maps show bands of cloud there too.

## Files

| File | What it is |
|---|---|
| `index.html` | The page. Since 8 December 2026 it loads its data from `frames.json`, and all the sky-map pages share one layout. |
| `frames/HHMM.webp`, `frames/HHMM_true.webp` | The map at 11 km at HH:MM UTC: brightness against clear sky, and true colour. One pixel is one cell of 250 m, north is up. `frames.json` gives the corners (`extent_lon_lat`: west, east, south, north). |
| `frames/HHMM_layer.webp`, `frames/HHMM_layer_true.webp` | The same map at 10.74 km. The corners are under `layer.extent_lon_lat`. |
| `frames/HHMM_tiles.webp`, `frames/HHMM_tiles_true.webp` | The same map with a height for each 50 km tile (the third choice), on the grid of the 11 km map. Hatched: 5 km cells where the cameras do not measure the tile's height. `frames.json` holds the tiles under `tiles`: their corners (`boxes`: south, west, north, east), each map's tile heights (`h`, km; null where no two sites overlap in the tile), and whether the cameras measure that height in a cell of the tile (`meas`). |
| `frames/<scan>_east_<kind>.webp`, `frames/<scan>_west_<kind>.webp` | The GOES-East (GOES-19) and GOES-West (GOES-18) scan nearest each map. `<scan>` is the scan start (UTC), and `<kind>` is `ir` (10.3 µm) or `btd` (10.3 − 12.3 µm). North up, 500 m a pixel, transparent where the satellite has no data. `frames.json` gives the corners under `goes.extent_lon_lat` and the picture of each map under `goes.files`. |
| `frames.json` | Each map's time, cameras, coverage and aircraft (positions and tails, line test, heading); borders; camera sites; the height fit (`layer`); the satellite pictures (`goes`). `steps` holds the slider's steps, one a minute: the map that each step shows (`k`) and, between maps, the aircraft (`ac`, and `lac` on the 10.74 km layer). Each map's own step is its `s`. An aircraft of a step: index in `planes`, altitude band, flight level, latitude, longitude, 1 when a camera of the map has it in view, heading (degrees from north), and its tail (its own places over the last minute) as latitude-longitude pairs, one every 15 s. |
| `planes/` | Close-ups of the aircraft in the camera pictures. `HEX_line.webp` is the best line test. |
| `sky.mp4`, `sky_layer.mp4` | The maps as movies, at 11 km and at 10.74 km, with one frame a minute and the aircraft. |
| `data/layer_lineopen.json` | The height fit of the page. |
| `data/layer_*_cmp.json` | The comparison of the star filters (`layer_cmp.json`: no filter). |
| `data/adsb_southdakota_moon.jsonl.gz`, `.summary.json` | ADS-B positions in 41.0-47.5° N, 106.0-94.5° W, 06:30-13:30 UTC, 15,000 ft and higher, from the adsb.lol daily history (ODbL 1.0). Aircraft whose owners opted out of public display (PIA, LADD) are removed. |

## Limits

- The pictures of one map have release times within 31 s of the map's time (17 s in the median map). But their real capture times are uncertain by up to about 2 minutes, which blurs the agreement.
- Moonlight is faint, and near moonrise and dawn the sky brightness changes fast.
- The camera calibrations come from the worldscope camera records (release-2026-11-02).

Pictures: SD Mesonet (South Dakota State University) and KELOLAND webcams; please do not redistribute. Aircraft: adsb.lol daily history, ODbL 1.0. Satellite: NOAA GOES-19 and GOES-18 ABI, from NOAA's public archive.
