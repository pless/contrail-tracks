# South Dakota and NE Wyoming sky maps, 4 December 2026: the data

These are the files of the page <https://pless.github.io/contrail-tracks/sky-maps/southdakota-wyoming-2026-12-04/>.
Robert Pless, George Washington University. They are shared for discussion. Please do not redistribute the pictures.

## What the page shows

- 194 calibrated webcams look up at the sky: 145 cameras of the South Dakota Mesonet (South Dakota State University), 48 of the Wyoming Mesonet (University of Wyoming) and 1 KELOLAND webcam.
- The page has one map every 5 minutes, from 16:18 to 23:08 UTC (83 maps). A map uses each camera's picture nearest its time, if that picture is within 200 s of it.
  - The SD Mesonet cameras send a new picture every 5 minutes, so they are in nearly every map.
  - The Wyoming Mesonet cameras send one every 15 minutes, so they are in 48 of the 83 maps. In the other maps, the sky over Wyoming is empty.
  - The KELOLAND webcam sends one every minute.
- Each map puts all clouds and contrails on one level surface. A switch picks the surface:
  - **3.58 km** above sea level, the height where the cameras agree best (see below). The page opens on this one. It suits the mid-level cloud deck of this day.
  - **11 km**, near cruise height. It suits contrails and cirrus. Clouds of the mid-level deck land much too far from their cameras on it: a cloud at 3.58 km seen 20° above the horizon lies 8 km from its camera, but on the 11 km surface it lands 28 km away.
- At 3.58 km and 10° or more of elevation, a camera sees the layer only out to about 12 to 18 km. So the 3.58 km maps cover only about 12% of the box, as patches around the cameras.
- The aircraft move every minute (411 steps). Between two maps, the page shows the nearer map, with each aircraft at its own place (ADS-B) at that minute. So an aircraft can be up to 2.5 minutes ahead of or behind the clouds of its map. An airplane shape marks each aircraft and points where it flies. A short dashed tail behind it is its track over the last minute. A faint airplane: no camera of the map has it in view. A contrail lies under its airplane only when the aircraft flies near the height of the surface.
- **White lines with a dark edge** are contrails that the line test found (see the page's notes): 20 lines from 18 aircraft, in 18 of the 83 maps.
  - Each line is the line found in one camera picture, projected to the height of the aircraft that made it (ADS-B). So it lies in its own place on both surfaces, and it does not move when the surface changes.
  - A line shows only the part that the test checked: up to the aircraft's last 3 minutes, at the time of that picture.
  - About 1 line in 5 that the test finds is not a contrail. Here, all 20 lines belong to aircraft at cruise height (32,200 to 43,400 ft). 15 of them lie a median 1.5 km from their aircraft's track: the forecast wind across the tracks (about 10 m/s) moves a contrail about 1 km in 90 s. The other 5 lie 5 to 15 km from the track, so they are probably not the contrail of that aircraft. Two Wyoming Mesonet pictures each serve two maps, so 2 of the 20 lines show twice.
- Each point of a map comes from the camera that sees it most steeply. Each picture is divided by its camera's clear sky, so that clouds and contrails stand out. The true-colour switch shows the pictures as they are.
- Thin white lines are state borders.
- A menu puts a satellite picture over the map, from GOES-East or GOES-West. It shows true colour, the 1.37 µm cirrus band, the difference of two infrared bands (10.3 − 12.3 µm), where thin ice cloud and contrails show bright, or the 10.3 µm infrared, where cold high cloud shows white. A slider blends it with the camera map. The satellite does not correct for height, so its clouds lie some kilometres from the same clouds on the camera map (see below).
- Click a row of the aircraft list, and the page moves to that aircraft on the map: a ring and its name mark it, and a dotted line shows its whole track over the maps (added on 8 December 2026).

## Files

| File | What it is |
|---|---|
| `index.html` | The page. Since 8 December 2026 it loads its data from `frames.json`, and all the sky-map pages share one layout. |
| `frames/HHMM.webp`, `frames/HHMM_true.webp` | The map at 11 km at HH:MM UTC: brightness against the camera's clear sky, and true colour. One pixel is one cell of 250 m, north is up. `frames.json` gives the corners (`extent_lon_lat`: west, east, south, north). |
| `frames/HHMM_layer.webp`, `frames/HHMM_layer_true.webp` | The same map at 3.58 km. The corners are in `frames.json` under `layer.extent_lon_lat`. |
| `frames/<scan>_east_<kind>.webp`, `frames/<scan>_west_<kind>.webp` | The GOES-East (GOES-19) and GOES-West (GOES-18) scan nearest each map. `<scan>` is the scan start (UTC), and `<kind>` is `true` (true colour), `cirrus` (1.37 µm), `btd` (10.3 − 12.3 µm) or `ir` (10.3 µm). North up, 500 m a pixel, transparent where the satellite has no data. `frames.json` gives the corners under `goes.extent_lon_lat` and the picture of each map under `goes.files`. |
| `frames.json` | Each map's time, cameras, coverage and aircraft (positions and tails, line test, heading), and the borders and the camera sites. `layer` holds the height fit that the page draws. `ct` holds each map's contrail lines: aircraft, height (ft), the line as latitude-longitude pairs, the camera, the picture's time and the line test's z. `steps` holds the slider's steps, one a minute: the map that each step shows (`k`) and, between maps, the aircraft (`ac`, and `lac` on the 3.58 km layer). Each map's own step is its `s`. An aircraft of a step: index in `planes`, altitude band, flight level, latitude, longitude, 1 when a camera of the map has it in view, heading (degrees from north), and its tail (its own places over the last minute) as latitude-longitude pairs, one every 15 s. |
| `planes/` | Close-ups of the aircraft in the camera pictures. `HEX_line.webp` is the best line test. |
| `sky.mp4`, `sky_layer.mp4` | The maps as movies, at 11 km and at 3.58 km, with one frame a minute and the contrail lines. |
| `data/layer_all.json` | The height fit (see below). |

## The height fit (`data/layer_all.json`)

The question: if all clouds lie on one level surface, which height makes the cameras agree best?

1. For each trial height from 2.5 to 15 km, every 250 m, each camera's picture goes onto that surface, on cells of 500 m.
2. The signal is the log of the picture's brightness over the camera's clear sky. Details of about 0.5 to 4 km stay; slow changes across the picture are removed.
3. Cameras within 1 km of each other count as one site (104 sites).
4. Where two or more sites see the same cell, each pair of sites adds the product of their values. The agreement `rho` is the correlation between sites over all such cells and maps.
5. A cloud at the true height H falls on the same cell for every site. At a trial height h, two sites B km apart put it B(1 − h/H) km apart, so `rho` peaks at H.
6. A height counts only where two or more sites see 100 km² or more of the surface. In the median map, this holds from 3.25 km up (102 km² at 3.25 km, 28 km² at 3 km, 5 km² at 2.75 km).

Result:

- The best fixed layer is at **3.58 km** (agreement 0.123). The agreement falls to 0.062 at 4 km and to 0.015 at 5 km.
- A second, much weaker peak lies at 9.5 km (0.009; at 11 km 0.003). It probably comes from contrails and cirrus near cruise height, seen through the gaps of the deck.
- Each map's own best height has a median of 3.68 km, and the middle half lies from 3.50 to 4.00 km. Its median is 4.45 km at 16 UTC, 4.17 km at 17 UTC and 3.5 to 3.8 km from 18 UTC on. No map has its own best height near cruise height.
- In 22 of the 83 maps, the best height is the lowest height that counts in that map. There, the true height may be lower.

**A check with airport reports (METAR):** the heights here are above sea level, that is, the reported height above the ground plus the airport's elevation.

- In the west and the middle of the map (west of 99.5° W), the lowest broken or overcast layer had a median base of 3.1 km from 16 to 23 UTC. The middle half of the 95 reports lies from 2.8 to 3.8 km. For example, at 18 UTC: Pine Ridge 2.7 km, Chadron 3.0 km, Pierre 3.6 km, Sheridan 3.8 km, Gillette 3.9 km, Spearfish 3.9 km and Rapid City 4.3 km.
- 56 other reports there had no broken or overcast layer below 12,000 ft (3.7 km) above the ground, the highest that automatic stations report.
- In the east (Huron, Mitchell, Yankton, Watertown, Sioux Falls), a low overcast lay at 0.5 to 0.8 km all day, only 100 to 400 m above the ground.

So the cameras' 3.58 km lies inside the range of the bases of the mid-level deck, about 0.5 km above their median. The cameras cannot test heights below 3.25 km here, so where the base is lower, their best height probably stops at that limit. The low overcast in the east is far below the heights that the cameras can test.

## The aircraft

- **Source:** adsb.fi open data (<https://adsb.fi>), read live every 10 s during the capture, at 15,000 ft and higher, in the map's box and 2° around it (40.5-49.5° N, 111.5-94.4° W). 495 aircraft crossed the maps.
- Aircraft whose owners opted out of public display (PIA, LADD) are removed.
- adsb.fi open data is for personal, non-commercial use. This folder therefore does not hold the raw positions. `frames.json` holds only what the page draws: each aircraft's place once a minute and its tail.
- **Wind** (for the line test and the close-ups): the ECMWF IFS forecast at each point, because adsb.fi gives no wind reports. All 5,949 wind points lie inside the stored forecast.

## The satellite pictures

- **Source:** NOAA GOES-19 (GOES-East, over 75° W) and GOES-18 (GOES-West, over 137° W). These are ABI Level 1b radiances of the CONUS sector, one scan every 5 minutes, from NOAA's public archive on AWS (`noaa-goes19`, `noaa-goes18`).
- **Time:** each map shows the scan nearest the map's time. A CONUS scan reaches these latitudes about 30 s after it starts.
- **True colour:** bands 1 (0.47 µm), 2 (0.64 µm) and 3 (0.86 µm). Green is 0.45 × red + 0.1 × near infrared + 0.45 × blue. Each band is divided by the sine of the sun's elevation (0.1 at least), then raised to the power 1/2.2.
- **Cirrus band:** band 4 (1.37 µm), divided the same way. Black is 0 and white is 0.25 or more. Water vapour absorbs this band low in the air, so only high ice cloud shows.
- **10.3 − 12.3 µm:** the brightness temperature of band 13 minus that of band 15. Black is −1 K or less and white is 5 K or more. Thin ice cloud and contrails show bright.
- **10.3 µm infrared:** the brightness temperature of band 13. Black is 300 K or warmer and white is 210 K or colder. High cloud is cold, so it shows white. It needs no daylight, so it still shows the clouds at the end of the day, when the sun is low.
- Pixels with a quality flag of 2 or 3 are left out (transparent).
- **No correction for height (parallax):** each pixel is drawn where the satellite's line of sight meets the ground (the WGS84 ellipsoid). So a cloud shows moved away from the satellite. Over the middle of the map, GOES-East shows a cloud 3.58 km up about 6 km to the north-west, and a cloud 11 km up about 18 km. GOES-West shows them about 7 and 21 km to the north-east. The same cloud therefore lies that far apart on the satellite picture and on the camera map.
- **Pixel size here:** GOES-East 0.6 × 0.9 km in the red band and 2.6 × 3.8 km in the infrared bands; GOES-West 0.7 × 1.0 km and 3.0 × 4.1 km. The pictures are resampled to 500 m (bilinear).
- **Coverage:** GOES-West's CONUS sector ends near 100° W at these latitudes, so its pictures cover only the western part of the map (64%).

## Limits

- The pictures of one map come from up to 200 s before or after its time. A cloud moves several kilometres in that time.
- A picture's time is the camera's Last-Modified time less its measured delay, as the camera records give it. It is not checked against the aircraft here.
- One fixed height for the whole day is a first pass. This day had at least three layers: a low overcast in the east, a mid-level deck in the west and the middle, and contrails and cirrus near cruise height.
- The camera calibrations come from the worldscope camera records (release-2026-11-02).

Pictures: SD Mesonet (South Dakota State University), Wyoming Mesonet (University of Wyoming) and KELOLAND webcams; please do not redistribute. Aircraft: [adsb.fi](https://adsb.fi) open data. Satellite: NOAA GOES-19 and GOES-18 ABI, from NOAA's public archive. Cloud bases: airport reports (METAR) from the NOAA Aviation Weather Center.
