# Florida sky maps, 4 December 2026: the data

These are the files of the page <https://pless.github.io/contrail-tracks/sky-maps/florida-2026-12-04/>.
Robert Pless, George Washington University. They are shared for discussion. Please do not redistribute the pictures.

## What the page shows

- 180 calibrated webcams in Florida look up at the sky: 173 WeatherSTEM cameras and 7 Ambient Weather cameras. One WeatherSTEM camera (FSWN Highlands Lake Placid) is left out of the maps, because it now sends pictures of 1280 × 720 pixels and its calibration is for 1920 × 1080.
- The page has one map every 5 minutes, from 16:22 to 21:57 UTC (68 maps). A map uses each camera's picture nearest its time, if that picture is within 200 s of it.
  - The cameras send a new picture about every minute.
  - WeatherSTEM allows one request a second for its whole service, so the capture took a picture from each WeatherSTEM camera about every 3 minutes.
- Each map puts all clouds and contrails on one level surface. A switch picks the surface:
  - **1.75 km**, the height where the cameras agree best (see below). The page opens on this one. It suits the low cumulus of this day.
  - **11 km**, near cruise height. It suits contrails and cirrus. Low clouds land much too far from their cameras on it: a cloud at 1.75 km seen 20° above the horizon lies 5 km from its camera, but on the 11 km surface it lands 30 km away.
- At 1.75 km and 10° or more of elevation, a camera sees the layer only out to about 10 km. So the 1.75 km maps cover only about 1% of the box, as small patches around the cameras.
- The aircraft move every minute (335 steps). Between two maps, the page shows the nearer map, with each aircraft at its own place (ADS-B) at that minute. So an aircraft can be up to 2.5 minutes ahead of or behind the clouds of its map. An airplane shape marks each aircraft and points where it flies. A short dashed tail behind it is its track over the last minute. A faint airplane: no camera of the map has it in view. A contrail lies under its airplane only when the aircraft flies near the height of the surface.
- **White lines with a dark edge** are contrails that the line test found (see the page's notes): 101 lines from 93 aircraft, in 50 of the 68 maps.
  - Each line is the line found in one camera picture, projected to the height of the aircraft that made it (ADS-B). So it lies in its own place on both surfaces, and it does not move when the surface changes.
  - A line shows only the part that the test checked: up to the aircraft's last 3 minutes, at the time of that picture.
  - About 1 line in 5 that the test finds is not a contrail. Here, 8 of the 101 lines belong to aircraft below FL250 (17,200 to 24,900 ft). The air over Florida is normally too warm for contrails at those heights, so these lines are probably cloud edges.
- Each point of a map comes from the camera that sees it most steeply. Each picture is divided by its camera's clear sky, so that clouds and contrails stand out. The true-colour switch shows the pictures as they are.
- White lines are state borders and coastlines.
- A menu puts a GOES-East satellite picture over the map. It shows true colour, the 1.37 µm cirrus band, the difference of two infrared bands (10.3 − 12.3 µm), where thin ice cloud and contrails show bright, or the 10.3 µm infrared, where cold high cloud shows white. A slider blends it with the camera map. GOES-West's 5-minute sector does not reach Florida.
- Click a row of the aircraft list, and the page moves to that aircraft on the map: a ring and its name mark it, and a dotted line shows its whole track over the maps (added on 8 December 2026).

## Files

| File | What it is |
|---|---|
| `index.html` | The page. Since 8 December 2026 it loads its data from `frames.json`, and all the sky-map pages share one layout. |
| `frames/HHMM.webp`, `frames/HHMM_true.webp` | The map at 11 km at HH:MM UTC: brightness against the camera's clear sky, and true colour. One pixel is one cell of 500 m, north is up. `frames.json` gives the corners (`extent_lon_lat`: west, east, south, north). |
| `frames/HHMM_layer.webp`, `frames/HHMM_layer_true.webp` | The same map at 1.75 km. The corners are in `frames.json` under `layer.extent_lon_lat`. |
| `frames/<scan>_east_<kind>.webp` | The GOES-East (GOES-19) scan nearest each map. `<scan>` is the scan start (UTC), and `<kind>` is `true` (true colour), `cirrus` (1.37 µm), `btd` (10.3 − 12.3 µm) or `ir` (10.3 µm). North up, 500 m a pixel. `frames.json` gives the corners under `goes.extent_lon_lat` and the picture of each map under `goes.files`. |
| `frames.json` | Each map's time, cameras, coverage and aircraft (positions and tails, line test, heading), and the borders and the camera sites. `layer` holds the height fit that the page draws. `ct` holds each map's contrail lines: aircraft, height (ft), the line as latitude-longitude pairs, the camera, the picture's time and the line test's z. `steps` holds the slider's steps, one a minute: the map that each step shows (`k`) and, between maps, the aircraft (`ac`, and `lac` on the 1.75 km layer). Each map's own step is its `s`. An aircraft of a step: index in `planes`, altitude band, flight level, latitude, longitude, 1 when a camera of the map has it in view, heading (degrees from north), and its tail (its own places over the last minute) as latitude-longitude pairs, one every 15 s. |
| `planes/` | Close-ups of the aircraft in the camera pictures. `HEX_line.webp` is the best line test. |
| `sky.mp4`, `sky_layer.mp4` | The maps as movies, at 11 km and at 1.75 km, with one frame a minute and the contrail lines. |
| `data/layer_low.json` | The height fit (see below). |

## The height fit (`data/layer_low.json`)

The question: if all clouds lie on one level surface, which height makes the cameras agree best?

1. For each trial height from 0.5 to 4 km, every 250 m, each camera's picture goes onto that surface, on cells of 500 m.
2. The signal is the log of the picture's brightness over the camera's clear sky. Details of about 0.5 to 4 km stay; slow changes across the picture are removed.
3. Cameras within 1 km of each other count as one site (170 sites).
4. Where two or more sites see the same cell, each pair of sites adds the product of their values. The agreement `rho` is the correlation between sites over all such cells and maps.
5. A cloud at the true height H falls on the same cell for every site. At a trial height h, two sites B km apart put it B(1 − h/H) km apart, so `rho` peaks at H.
6. A height counts only where two or more sites see 100 km² or more of the surface. For the whole day, this holds in the median map from 1.75 km up (127 km² at 1.75 km, 83 km² at 1.5 km, 1 km² at 1 km). Lower down, the cameras of a site pair hardly see the same sky.

Result:

- The best fixed layer is at **1.75 km** (agreement 0.085; at 4 km it is 0.029).
- The agreement is higher at 1 and 1.25 km (0.17 and 0.13), but there the sites share too little sky for the value to count. So the true layer is probably lower than 1.75 km.
- Each map's own best height rises through the afternoon. Its median is 1.5 km at 16 and 17 UTC, 1.9 km at 18 and 19 UTC, 2.45 km at 20 UTC and 2.75 km at 21 UTC. Over the day, the median is 1.98 km and the middle half is 1.75 to 2.5 km.
- In 27 of the 68 maps, the best height is the lowest height that counts in that map (13 of the 20 maps at 16 and 17 UTC, none at 21 UTC). There too, the true height may be lower.

**A check with airport reports (METAR):** Florida is nearly at sea level, so the reported heights above the ground are also heights above the sea.

- The lowest cloud bases over central and south Florida were mostly 0.2 to 0.7 km at 16 UTC, 0.6 to 1.2 km at 18 UTC and 0.7 to 1.3 km at 20 UTC. For example, at 18 UTC: Orlando 0.6 km, Tampa 0.8 km, Lakeland 0.9 km, Sarasota 1.0 km, Fort Myers 1.1 km.
- Several airports also reported a layer near 3 to 3.4 km, and high cloud at 6 to 7.6 km.
- Tallahassee and the Panhandle were overcast at only 90 to 210 m all afternoon, and Gainesville until 17 UTC.

So the cloud bases rose through the afternoon, as the cameras' heights do, but they were about 0.5 to 1 km lower. The cameras cannot measure below about 1.5 km here, and the higher layers pull their heights up. The 1.75 km layer is a compromise: it lies above most cumulus bases, and below the higher layers.

## The aircraft

- **Source:** adsb.fi open data (<https://adsb.fi>), read live every 10 s during the capture, at 15,000 ft and higher, in the map's box and 2° around it (22-33° N, 90-78° W). 1,948 aircraft crossed the maps.
- Aircraft whose owners opted out of public display (PIA, LADD) are removed.
- adsb.fi open data is for personal, non-commercial use. This folder therefore does not hold the raw positions. `frames.json` holds only what the page draws: each aircraft's place once a minute and its tail.
- **Wind** (for the line test and the close-ups): the ECMWF IFS forecast at each point, because adsb.fi gives no wind reports. The stored forecast covers 24-31° N, 88-80° W. For the 13% of the points outside it, the wind is taken as zero.

## The satellite pictures

- **Source:** NOAA GOES-19 (GOES-East, over 75° W). These are ABI Level 1b radiances of the CONUS sector, one scan every 5 minutes, from NOAA's public archive on AWS (`noaa-goes19`).
- **Time:** each map shows the scan nearest the map's time. A CONUS scan reaches these latitudes about 30 s after it starts.
- **True colour:** bands 1 (0.47 µm), 2 (0.64 µm) and 3 (0.86 µm). Green is 0.45 × red + 0.1 × near infrared + 0.45 × blue. Each band is divided by the sine of the sun's elevation (0.1 at least), then raised to the power 1/2.2.
- **Cirrus band:** band 4 (1.37 µm), divided the same way. Black is 0 and white is 0.25 or more. Water vapour absorbs this band low in the air, so only high ice cloud shows.
- **10.3 − 12.3 µm:** the brightness temperature of band 13 minus that of band 15. Black is −1 K or less and white is 5 K or more. Thin ice cloud and contrails show bright.
- **10.3 µm infrared:** the brightness temperature of band 13. Black is 300 K or warmer and white is 210 K or colder. High cloud is cold, so it shows white. Low cumulus are nearly as warm as the ground here, so they show only faintly.
- Pixels with a quality flag of 2 or 3 are left out (transparent).
- **No correction for height (parallax):** each pixel is drawn where the satellite's line of sight meets the ground (the WGS84 ellipsoid). So a cloud shows moved away from the satellite. Over the middle of the map, GOES-East shows a cloud 1.75 km up about 1 km to the north, and a cloud 11 km up about 7 km to the north.
- **Pixel size here:** 0.5 × 0.6 km in the red band and 2.1 × 2.5 km in the infrared bands. The pictures are resampled to 500 m (bilinear).

## Limits

- The pictures of one map come from up to 200 s before or after its time. A cloud moves several kilometres in that time.
- A picture's time is the camera's Last-Modified time less its measured delay, as the camera records give it. It is not checked against the aircraft here.
- One fixed height for the whole day is a first pass: the cumulus bases rose through the afternoon, and there were higher layers too.
- The camera calibrations come from the worldscope camera records (release-2026-11-02).

Pictures: WeatherSTEM and Ambient Weather webcams; please do not redistribute. Aircraft: [adsb.fi](https://adsb.fi) open data. Satellite: NOAA GOES-19 ABI, from NOAA's public archive. Cloud bases: airport reports (METAR) from the NOAA Aviation Weather Center.
