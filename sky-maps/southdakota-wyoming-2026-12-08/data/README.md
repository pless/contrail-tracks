# South Dakota and NE Wyoming sky maps, 8 December 2026: the data

These are the files of the page <https://pless.github.io/contrail-tracks/sky-maps/southdakota-wyoming-2026-12-08/>.
Robert Pless, George Washington University. They are shared for discussion. Please do not redistribute the pictures.

## What the page shows

- 194 calibrated webcams look up at the sky: 145 cameras of the South Dakota Mesonet (South Dakota State University), 48 of the Wyoming Mesonet (University of Wyoming) and 1 KELOLAND webcam. These are the same cameras as on 7 December.
- A computer on Google Colab fetched the pictures from 18:30 to 23:30 UTC. The ECMWF forecast of that morning picked the day: over these cameras, contrails could form everywhere from 18 to 22 UTC and persist over 29 to 49 of them.
- The page has one map every 5 minutes, from 18:28 to 23:23 UTC (60 maps). A map uses each camera's picture nearest its time, if that picture is within 200 s of it. A map has 141 to 194 cameras (189 in the median map).
- In Pierre, the sun is 8° or more up until 21:59 UTC, and it sets at 23:01 UTC. In Sioux Falls, these times are 21:49 and 22:50 UTC; in Gillette, 22:20 and 23:22 UTC. The maps after about 22:00 UTC have a low sun, so their colours are wrong.
- Each map puts all clouds and contrails on one level surface. A switch picks the surface:
  - **8.29 km** above sea level, the height where the cameras agree best (see below). The page opens on this one.
  - **11 km**, near cruise height, as on the other pages.
- At 8.29 km and 10° or more of elevation, a camera sees the layer out to about 41 km. In the median map, one camera or more sees 49% of the box at 8.29 km, and two or more see 20%. At 11 km, the values are 60% and 38%.
- The aircraft move every minute (296 steps). Between two maps, the page shows the nearer map, with each aircraft at its own place (ADS-B) at that minute. So an aircraft can be up to 2.5 minutes ahead of or behind the clouds of its map. An airplane shape marks each aircraft and points where it flies. A short dashed tail behind it is its track over the last minute. A faint airplane: no camera of the map has it in view. A contrail lies under its airplane only when the aircraft flies near the height of the surface.
- Click a row of the aircraft list, and the page moves to that aircraft on the map: a ring and its name mark it, and a dotted line shows its whole track over the maps.
- **White lines with a dark edge** are contrails that the line test found (see the page's notes): 59 lines from 42 aircraft, in 39 of the 60 maps.
  - Each line is the line found in one camera picture, projected to the height of the aircraft that made it (ADS-B). So it lies in its own place on both surfaces, and it does not move when the surface changes.
  - A line shows only the part that the test checked: up to the aircraft's last 3 minutes, at the time of that picture.
  - The lines lie at 6.9 to 12.4 km (22,800 to 40,600 ft; median 10.8 km, FL355). One belongs to an aircraft below FL250: N422AH at 22,800 ft. Its close-up shows a long straight line along its track, but this page does not check that this aircraft made it.
  - In 8 close-ups picked at random, all 8 show a contrail along the aircraft's track.
- Each point of a map comes from the camera that sees it most steeply. Each picture is divided by its camera's clear sky, so that clouds and contrails stand out. The true-colour switch shows the pictures as they are.
- Thin white lines are state borders.
- A menu and a slider blend a satellite picture over the map: GOES-East or GOES-West, in true colour, in the 1.37 µm cirrus band, as the difference of two infrared bands (10.3 − 12.3 µm), where thin ice cloud and contrails show bright, or in the 10.3 µm infrared. GOES-East shows bands of cirrus that run from south-west to north-east over the western half of the map, and a clear sky in the east. The satellite does not correct for height, so its clouds lie 13 to 21 km from the same clouds on the camera map (see below).

## Files

| File | What it is |
|---|---|
| `index.html` | The page. It loads its data from `frames.json`. |
| `frames/HHMM.webp`, `frames/HHMM_true.webp` | The map at 11 km at HH:MM UTC: brightness against the camera's clear sky, and true colour. One pixel is one cell of 500 m, north is up. `frames.json` gives the corners (`extent_lon_lat`: west, east, south, north). |
| `frames/HHMM_layer.webp`, `frames/HHMM_layer_true.webp` | The same map at 8.29 km. The corners are in `frames.json` under `layer.extent_lon_lat`. |
| `frames/<scan>_east_<kind>.webp`, `frames/<scan>_west_<kind>.webp` | The GOES-East (GOES-19) and GOES-West (GOES-18) scan nearest each map. `<scan>` is the scan start (UTC), and `<kind>` is `true` (true colour), `cirrus` (1.37 µm), `btd` (10.3 − 12.3 µm) or `ir` (10.3 µm). North up, 500 m a pixel, transparent where the satellite has no data. `frames.json` gives the corners under `goes.extent_lon_lat` and the picture of each map under `goes.files`. |
| `frames.json` | Each map's time, cameras, coverage and aircraft (positions and tails, line test, heading), and the state borders and the camera sites. `layer` holds the height fit that the page draws; `goes` the satellite pictures. `ct` holds each map's contrail lines: aircraft, height (ft), the line as latitude-longitude pairs, the camera, the picture's time and the line test's z. `steps` holds the slider's steps, one a minute: the map that each step shows (`k`) and, between maps, the aircraft (`ac`, and `lac` on the 8.29 km layer). Each map's own step is its `s`. An aircraft of a step: index in `planes`, altitude band, flight level, latitude, longitude, 1 when a camera of the map has it in view, heading (degrees from north), and its tail (its own places over the last minute) as latitude-longitude pairs, one every 15 s. |
| `planes/` | Close-ups of the aircraft in the camera pictures. `HEX_line.webp` is the best line test. |
| `sky.mp4`, `sky_layer.mp4` | The maps as movies, at 11 km and at 8.29 km, with one frame a minute and the contrail lines. |
| `data/layer_high.json` | The height fit of the page: heights from 3 to 15 km. |
| `data/layer_all.json` | The same fit, with heights from 1 to 15 km. |

## The height fit

The question: if all clouds lie on one level surface, which height makes the cameras agree best?

1. For each trial height, every 250 m, each camera's picture goes onto that surface, on cells of 500 m.
2. The signal is the log of the picture's brightness over the camera's clear sky. Details of about 0.5 to 4 km stay; slow changes across the picture are removed.
3. Cameras within 1 km of each other count as one site (104 sites).
4. Where two or more sites see the same cell, each pair of sites adds the product of their values. The agreement `rho` is the correlation between sites over all such cells and maps.
5. A cloud at the true height H falls on the same cell for every site. At a trial height h, two sites B km apart put it B(1 − h/H) km apart, so `rho` peaks at H.
6. A height counts only where two or more sites see 100 km² or more of the surface. Here, this holds from 2.75 km up.

Result:

- The best fixed layer is at **8.29 km** (agreement 0.048; 0.014 at 11 km). Both fits give it: `layer_high.json` from 3 km up, and `layer_all.json` from 1 km up. The agreement is weaker than on 7 December (0.124), so this day's layer is less sure.
- A second bump lies near 4.0 km (0.031).
- Each map's own best height is high or low. All 12 maps from 18:28 to 19:23 UTC have it at 8.0 to 9.7 km, and so do 9 later maps (21 in all). 35 maps have it at 3.25 to 4.9 km, most of them after 19:30 UTC, when the sun gets lower. 4 maps lie between (5.0 to 5.8 km).

**A check with airport reports (METAR):** the heights here are above sea level, that is, the reported height above the ground plus the airport's elevation.

- Sioux Falls, Aberdeen, Watertown, Huron, Mitchell, Yankton, Pierre, Mobridge, Philip, Rapid City, Winner, Hettinger, Gillette and Sheridan, and Dickinson and Alexandria nearby, reported a clear sky below 12,000 ft above the ground (CLR) from 17 to 23 UTC. That is below about 4.0 to 5.0 km above sea level. These reports do not tell about higher cloud.
- So there was no cloud below about 4 to 5 km. Most of the low best heights of single maps (3.25 to 4.9 km) lie in that clear air, so they are probably not cloud. The 8.29 km layer is above what the airports report, so the reports neither confirm it nor rule it out.

## The aircraft

- **Source:** adsb.fi open data (<https://adsb.fi>), read live every 10 s during the capture, at 15,000 ft and higher, in the map's box and 2° around it (40.5-49.5° N, 111.5-94.4° W). 540 aircraft were read, and 349 crossed the maps.
- Aircraft whose owners opted out of public display (PIA, LADD) are removed.
- adsb.fi open data is for personal, non-commercial use. This folder therefore does not hold the raw positions. `frames.json` holds only what the page draws: each aircraft's place once a minute and its tail.
- **Wind** (for the line test and the close-ups): the ECMWF IFS forecast at each point, because adsb.fi gives no wind reports.

## The satellite pictures

- **Source:** NOAA GOES-19 (GOES-East, over 75° W) and GOES-18 (GOES-West, over 137° W). These are ABI Level 1b radiances of the CONUS sector, one scan every 5 minutes, from NOAA's public archive on AWS (`noaa-goes19`, `noaa-goes18`).
- **Time:** each map shows the scan nearest the map's time. A CONUS scan reaches these latitudes about 30 s after it starts.
- **True colour:** bands 1 (0.47 µm), 2 (0.64 µm) and 3 (0.86 µm). Green is 0.45 × red + 0.1 × near infrared + 0.45 × blue. Each band is divided by the sine of the sun's elevation (0.1 at least), then raised to the power 1/2.2. The sun sets at about 23:00 UTC, so the last maps are dark in true colour. Snow on the mountains of Wyoming is white, as cloud is; the cirrus band tells them apart.
- **Cirrus band:** band 4 (1.37 µm), divided the same way. Black is 0 and white is 0.25 or more. Water vapour absorbs this band low in the air, so only high ice cloud shows.
- **10.3 − 12.3 µm:** the brightness temperature of band 13 minus that of band 15. Black is −1 K or less and white is 5 K or more. Thin ice cloud and contrails show bright.
- **10.3 µm infrared:** the brightness temperature of band 13. Black is 300 K or warmer and white is 210 K or colder. High cloud is cold, so it shows white. It needs no daylight.
- Pixels with a quality flag of 2 or 3 are left out (transparent).
- **No correction for height (parallax):** each pixel is drawn where the satellite's line of sight meets the ground (the WGS84 ellipsoid). So a cloud shows moved away from the satellite. Over the middle of the map, GOES-East shows a cloud 8.29 km up about 13 km to the north-west, and a cloud 11 km up about 18 km. GOES-West shows them about 15 and 21 km to the north-east. The same cloud therefore lies that far apart on the satellite picture and on the camera map.
- **Pixel size here:** GOES-East 0.6 × 0.9 km in the red band and 2.6 × 3.8 km in the infrared bands; GOES-West 0.7 × 1.0 km and 3.0 × 4.1 km. The pictures are resampled to 500 m (bilinear).
- **Coverage:** GOES-West's CONUS sector ends near 100° W at these latitudes, so its pictures cover only the western part of the map (64%).

## Limits

- The pictures of one map come from up to 200 s before or after its time. A cloud moves several kilometres in that time.
- A picture's time is the camera's Last-Modified time less its measured delay, as the camera records give it. It is not checked against the aircraft here.
- One fixed height for the whole day is a first pass.
- The camera calibrations come from the worldscope camera records (release-2026-11-02).

Pictures: South Dakota Mesonet (South Dakota State University), Wyoming Mesonet (University of Wyoming) and KELOLAND webcams; please do not redistribute. Aircraft: [adsb.fi](https://adsb.fi) open data. Cloud reports: airport reports (METAR) from the NOAA Aviation Weather Center. Satellite: NOAA GOES-19 and GOES-18 ABI, from NOAA's public archive.
