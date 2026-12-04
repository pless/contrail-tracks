# South Dakota and NE Wyoming sky maps, 4 December 2026: the data

These are the files of the page <https://pless.github.io/contrail-tracks/sky-maps/southdakota-wyoming-2026-12-04/>.
Robert Pless, George Washington University. They are shared for discussion. Please do not redistribute the pictures.

**The first part of the day.** The page has the maps from 16:18 to 19:53 UTC. The capture continues until 23:15 UTC, and the page will be made again with the whole capture.

## What the page shows

- 194 calibrated webcams look up at the sky: 145 cameras of the South Dakota Mesonet (South Dakota State University), 48 of the Wyoming Mesonet (University of Wyoming) and 1 KELOLAND webcam.
- The page has one map every 5 minutes (44 maps). A map uses each camera's picture nearest its time, if that picture is within 200 s of it.
  - The SD Mesonet cameras send a new picture every 5 minutes, so they are in nearly every map.
  - The Wyoming Mesonet cameras send one every 15 minutes, so they are in about two maps of three (26 of the 44 maps). In the other maps, the sky over Wyoming is empty.
  - The KELOLAND webcam sends one every minute.
- The aircraft move every minute (216 steps). Between two maps, the page shows the nearer map, with each aircraft at its own place (ADS-B) at that minute. So an aircraft can be up to 2.5 minutes ahead of or behind the clouds of its map. An airplane shape marks each aircraft and points where it flies. A short dashed tail behind it is its track over the last minute. A faint airplane: no camera of the map has it in view.
- Each map puts all clouds and contrails on one level surface at 11 km. So a contrail lies under its airplane only when the aircraft flies near that height. A higher contrail shows nearer to the camera that sees it, and a lower one farther away.
- Each point of a map comes from the camera that sees it most steeply. Each picture is divided by its camera's clear sky, so that clouds and contrails stand out. The true-colour switch shows the pictures as they are.
- A menu puts a satellite picture over the map, from GOES-East or GOES-West. It shows true colour, the 1.37 µm cirrus band, or the difference of two infrared bands (10.3 − 12.3 µm), where thin ice cloud and contrails show bright. A slider blends it with the camera map. The satellite does not correct for height, so its clouds lie about 18 to 21 km from the same clouds on the camera map (see below).

## Files

| File | What it is |
|---|---|
| `index.html` | The page. All its numbers are also in `frames.json`. |
| `frames/HHMM.webp`, `frames/HHMM_true.webp` | The map at 11 km at HH:MM UTC: brightness against the camera's clear sky, and true colour. One pixel is one cell of 250 m, north is up. `frames.json` gives the corners (`extent_lon_lat`: west, east, south, north). |
| `frames/<scan>_east_<kind>.webp`, `frames/<scan>_west_<kind>.webp` | The GOES-East (GOES-19) and GOES-West (GOES-18) scan nearest each map. `<scan>` is the scan start (UTC), and `<kind>` is `true` (true colour), `cirrus` (1.37 µm) or `btd` (10.3 − 12.3 µm). North up, 500 m a pixel, transparent where the satellite has no data. `frames.json` gives the corners under `goes.extent_lon_lat` and the picture of each map under `goes.files`. |
| `frames.json` | Each map's time, cameras, coverage and aircraft (positions and tails, line test, heading), and the borders and the camera sites. `steps` holds the slider's steps, one a minute: the map that each step shows (`k`) and, between maps, the aircraft (`ac`). Each map's own step is its `s`. An aircraft of a step: index in `planes`, altitude band, flight level, latitude, longitude, 1 when a camera of the map has it in view, heading (degrees from north), and its tail (its own places over the last minute) as latitude-longitude pairs, one every 15 s. |
| `planes/` | Close-ups of the aircraft in the camera pictures. `HEX_line.webp` is the best line test. |
| `sky.mp4` | The maps as a movie, with one frame a minute. |

## The aircraft

- **Source:** adsb.fi open data (<https://adsb.fi>), read live every 10 s during the capture, at 15,000 ft and higher, in the map's box and 2° around it (40.5-49.5° N, 111.5-94.4° W). 337 aircraft crossed the maps.
- Aircraft whose owners opted out of public display (PIA, LADD) are removed.
- adsb.fi open data is for personal, non-commercial use. This folder therefore does not hold the raw positions. `frames.json` holds only what the page draws: each aircraft's place once a minute and its tail.
- **Wind** (for the line test and the close-ups): the ECMWF IFS forecast at each point, because adsb.fi gives no wind reports.

## The satellite pictures

- **Source:** NOAA GOES-19 (GOES-East, over 75° W) and GOES-18 (GOES-West, over 137° W). These are ABI Level 1b radiances of the CONUS sector, one scan every 5 minutes, from NOAA's public archive on AWS (`noaa-goes19`, `noaa-goes18`).
- **Time:** each map shows the scan nearest the map's time. A CONUS scan reaches these latitudes about 30 s after it starts.
- **True colour:** bands 1 (0.47 µm), 2 (0.64 µm) and 3 (0.86 µm). Green is 0.45 × red + 0.1 × near infrared + 0.45 × blue. Each band is divided by the sine of the sun's elevation (0.1 at least), then raised to the power 1/2.2.
- **Cirrus band:** band 4 (1.37 µm), divided the same way. Black is 0 and white is 0.25 or more. Water vapour absorbs this band low in the air, so only high ice cloud shows.
- **10.3 − 12.3 µm:** the brightness temperature of band 13 minus that of band 15. Black is −1 K or less and white is 5 K or more. Thin ice cloud and contrails show bright.
- Pixels with a quality flag of 2 or 3 are left out (transparent).
- **No correction for height (parallax):** each pixel is drawn where the satellite's line of sight meets the ground (the WGS84 ellipsoid). So a cloud shows moved away from the satellite. Over the middle of the map, GOES-East shows a cloud 11 km up about 18 km to the north-west, and GOES-West about 21 km to the north-east. The same cloud therefore lies that far apart on the satellite picture and on the camera map.
- **Pixel size here:** GOES-East 0.6 × 0.9 km in the red band and 2.6 × 3.8 km in the infrared bands; GOES-West 0.7 × 1.0 km and 3.0 × 4.1 km. The pictures are resampled to 500 m (bilinear).
- **Coverage:** GOES-West's CONUS sector ends near 100° W at these latitudes, so its pictures cover only the western part of the map (64%).

## Limits

- The pictures of one map come from up to 200 s before or after its time. A cloud moves several kilometres in that time.
- A picture's time is the camera's Last-Modified time less its measured delay, as the camera records give it. It is not checked against the aircraft here.
- A single height of 11 km is a simplification: the clouds can be at other heights, and then two cameras can show the same cloud at two places.
- The camera calibrations come from the worldscope camera records (release-2026-11-02).

Pictures: SD Mesonet (South Dakota State University), Wyoming Mesonet (University of Wyoming) and KELOLAND webcams; please do not redistribute. Aircraft: [adsb.fi](https://adsb.fi) open data. Satellite: NOAA GOES-19 and GOES-18 ABI, from NOAA's public archive.
