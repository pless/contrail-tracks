# Eastern Spain sky maps, 5 December 2026: the data

These are the files of the page <https://pless.github.io/contrail-tracks/sky-maps/spain-east-2026-12-05/>.
Robert Pless, George Washington University. They are shared for discussion. Please do not redistribute the pictures.

## What the page shows

- 133 calibrated webcams in eastern Spain look up at the sky:
  - 112 cameras of the AVAMET network (Associació Valenciana de Meteorologia);
  - 8 cameras of Calar Alto Observatory;
  - 7 cameras of the AllSky7 network;
  - 2 cameras of Balears Meteo, on Mallorca;
  - the all-sky camera of Observatorio Vallbona;
  - 3 cameras of weather stations at Almoster, Banyeres del Penedès and La Sénia.
- 48 more AVAMET cameras were in the capture, but their site refused the capture computer (Colab), so they are not in the maps.
- The page has one map every 5 minutes, from 07:00 to 16:45 UTC (118 maps). A map uses each camera's picture nearest its time, if that picture is within 200 s of it. A map has 100 to 109 cameras (105 in the median map).
  - Most cameras send a new picture every 1 to 5 minutes. The AVAMET cameras send one about every 2 minutes.
  - The AllSky7 cameras renew their picture only about every 2 hours, so they are in few maps.
- In Valencia, the sun rises at 07:12 UTC and sets at 16:33 UTC. It is 8° or more up from 08:02 to 15:43 UTC. The maps before about 08:00 and after about 15:45 UTC have a low sun, so their colours are wrong.
- Each map puts all clouds and contrails on one level surface. A switch picks the surface:
  - **9.13 km** above sea level, the height where the cameras agree best above 3 km (see below). The page opens on this one. It suits the cirrus and the contrails of this day.
  - **11 km**, near cruise height, as on the other pages.
- At 9.13 km and 10° or more of elevation, a camera sees the layer out to about 50 km. The cameras stand in a band along the coast, with Calar Alto in the south-west and Mallorca in the east. So in the median map, one camera or more sees 17% of the box at 9.13 km, and two or more see 11%. At 11 km, the values are 21% and 15%.
- The aircraft move every minute (587 steps). Between two maps, the page shows the nearer map, with each aircraft at its own place (ADS-B) at that minute. So an aircraft can be up to 2.5 minutes ahead of or behind the clouds of its map. An airplane shape marks each aircraft and points where it flies. A short dashed tail behind it is its track over the last minute. A faint airplane: no camera of the map has it in view. A contrail lies under its airplane only when the aircraft flies near the height of the surface.
- **White lines with a dark edge** are contrails that the line test found (see the page's notes): 231 lines from 179 aircraft, in 99 of the 118 maps.
  - Each line is the line found in one camera picture, projected to the height of the aircraft that made it (ADS-B). So it lies in its own place on both surfaces, and it does not move when the surface changes.
  - A line shows only the part that the test checked: up to the aircraft's last 3 minutes, at the time of that picture.
  - The lines lie at 5.6 to 12.5 km (median 10.9 km, FL359). 3 lines belong to aircraft below FL250. The air at those heights is normally too warm for contrails, so these lines are probably not contrails.
  - In 8 close-ups picked at random, 7 show a clear contrail along the aircraft's track. The eighth, at dawn, is not clear.
- Each point of a map comes from the camera that sees it most steeply. Each picture is divided by its camera's clear sky, so that clouds and contrails stand out. The true-colour switch shows the pictures as they are.
- White lines are coastlines.
- A menu and a slider blend a satellite picture over the map (added on 8 December 2026): Meteosat-12 of EUMETSAT, in true colour, as the cloud type RGB, where thin ice cloud and contrails show red, in the 0.6 µm visible band, or in the 10.5 µm infrared. The satellite does not correct for height, so its clouds lie about 9 to 11 km north of the same clouds on the camera map (see below).
- Click a row of the aircraft list, and the page moves to that aircraft on the map: a ring and its name mark it, and a dotted line shows its whole track over the maps (added on 8 December 2026).

## Files

| File | What it is |
|---|---|
| `index.html` | The page. Since 8 December 2026 it loads its data from `frames.json`, and all the sky-map pages share one layout. |
| `frames/HHMM.webp`, `frames/HHMM_true.webp` | The map at 11 km at HH:MM UTC: brightness against the camera's clear sky, and true colour. One pixel is one cell of 500 m, north is up. `frames.json` gives the corners (`extent_lon_lat`: west, east, south, north). |
| `frames/HHMM_layer.webp`, `frames/HHMM_layer_true.webp` | The same map at 9.13 km. The corners are in `frames.json` under `layer.extent_lon_lat`. |
| `frames/<slot>_mtg_<kind>.webp` | The Meteosat-12 picture nearest each map. `<slot>` is the start of the satellite's 10-minute scan (UTC), and `<kind>` is `true` (true colour), `ctype` (cloud type RGB), `vis` (0.6 µm) or `ir` (10.5 µm). North up, 500 m a pixel. `frames.json` gives the corners under `goes.extent_lon_lat` and the picture of each map under `goes.files`. |
| `frames.json` | Each map's time, cameras, coverage and aircraft (positions and tails, line test, heading), and the coastlines and the camera sites. `layer` holds the height fit that the page draws; `goes` the satellite pictures (from Meteosat-12 on this page). `ct` holds each map's contrail lines: aircraft, height (ft), the line as latitude-longitude pairs, the camera, the picture's time and the line test's z. `steps` holds the slider's steps, one a minute: the map that each step shows (`k`) and, between maps, the aircraft (`ac`, and `lac` on the 9.13 km layer). Each map's own step is its `s`. An aircraft of a step: index in `planes`, altitude band, flight level, latitude, longitude, 1 when a camera of the map has it in view, heading (degrees from north), and its tail (its own places over the last minute) as latitude-longitude pairs, one every 15 s. |
| `planes/` | Close-ups of the aircraft in the camera pictures. `HEX_line.webp` is the best line test. |
| `sky.mp4`, `sky_layer.mp4` | The maps as movies, at 11 km and at 9.13 km, with one frame a minute and the contrail lines. |
| `data/layer_high.json` | The height fit of the page: heights from 3 to 15 km. |
| `data/layer_all.json` | The same fit, with heights from 1 to 15 km. |

## The height fit

The question: if all clouds lie on one level surface, which height makes the cameras agree best?

1. For each trial height, every 250 m, each camera's picture goes onto that surface, on cells of 500 m.
2. The signal is the log of the picture's brightness over the camera's clear sky. Details of about 0.5 to 4 km stay; slow changes across the picture are removed.
3. Cameras within 1 km of each other count as one site (98 sites).
4. Where two or more sites see the same cell, each pair of sites adds the product of their values. The agreement `rho` is the correlation between sites over all such cells and maps.
5. A cloud at the true height H falls on the same cell for every site. At a trial height h, two sites B km apart put it B(1 − h/H) km apart, so `rho` peaks at H.
6. A height counts only where two or more sites see 100 km² or more of the surface. Here, this holds from 1.5 km up: in the median map, two or more sites see 116 km² at 1.5 km, but only 43 km² at 1.25 km.

Result:

- **From 3 km up** (`layer_high.json`), the best fixed layer is at **9.13 km** (agreement 0.070; 0.036 at 11 km). From 09:00 to 13:40 UTC, each map's own best height has a median of 9.06 km, and the middle half lies from 8.96 to 9.19 km.
- **From 1 km up** (`layer_all.json`), the agreement rises toward the lowest height that counts: 0.104 at 1.5 km. Before 09:00 and from 14:00 UTC, most maps have their own best height there (median 1.71 km; middle half 1.50 to 1.83 km). There, the true height is probably lower than the cameras can test.
- A small third bump lies near 3.75 km (0.014).

**A check with airport reports (METAR):** the heights here are above sea level, that is, the reported height above the ground plus the airport's elevation.

- Inland, fog and low cloud lay on the high plain and in the hills:
  - Albacete (704 m): fog, then overcast at 0.77 to 0.80 km, all day.
  - Teruel (1,024 m): fog until 10 UTC, then broken or overcast cloud at about 1.1 km, and a clear sky from 13 UTC.
  - Castellón (360 m): fog in the morning, then broken or overcast cloud at 0.5 to 1.2 km (and at 2.0 km at 14 UTC).
  - Zaragoza (245 m): overcast or broken cloud at about 0.6 km until 10 UTC, and a clear sky from 13 UTC.
- Over the islands and near Alicante, the cloud was higher:
  - Palma (Mallorca): broken or scattered cloud at 1.4 to 2.0 km all day.
  - Alicante: broken cloud at 0.8 to 1.9 km until 11 UTC, then scattered cloud near 1.9 km.
- On much of the coast there was little or no low cloud. Valencia, Barcelona and Almería reported CAVOK (no cloud below 1.5 km above the ground) most of the day. Valencia had a few clouds at 1.3 to 1.6 km from 13 to 15 UTC.
- The reports give no cirrus.

So in the morning and the afternoon, the cameras' best height of 1.5 km comes from this low cloud. That cloud lies at or below the lowest height that the cameras can test. The 9.13 km layer is the cirrus, with the contrails in it. The contrail lines lie higher, at a median of 10.9 km.

## The aircraft

- **Source:** adsb.fi open data (<https://adsb.fi>), read live every 10 s during the capture, at 15,000 ft and higher, in the map's box and 2° around it (35.0-43.8° N, 5.0° W-5.6° E). 1,448 aircraft were read, and 1,111 crossed the maps.
- Aircraft whose owners opted out of public display (PIA, LADD) are removed.
- adsb.fi open data is for personal, non-commercial use. This folder therefore does not hold the raw positions. `frames.json` holds only what the page draws: each aircraft's place once a minute and its tail.
- **Wind** (for the line test and the close-ups): the ECMWF IFS forecast at each point, because adsb.fi gives no wind reports.

## The satellite pictures

- **Source:** EUMETSAT's EUMETView map service (<https://view.eumetsat.int>), which needs no account. Its pictures come from FCI, the imager of Meteosat-12 (MTG-I1, over 0° longitude). The EUMETSAT Data Policy (January 2026) counts such pictures as Core products: free and unrestricted under CC BY 4.0, with a credit to EUMETSAT. They were added on 8 December 2026.
- **Time:** Meteosat-12 scans the whole disc every 10 minutes, from south to north. It reaches these latitudes about 8 minutes after the scan's start (from the scan geometry; not measured here). Each map shows the scan whose pass over this area is nearest the map's time, so the satellite looked up to 5 minutes before or after the map. The page gives the scan's start.
- **True colour:** EUMETSAT's true-colour picture, 1 km under the satellite. Before sunrise it is empty, and the page says so.
- **Cloud type RGB:** red is the 1.38 µm band, green 0.64 µm and blue 1.61 µm, 1 km under the satellite. Water vapour absorbs 1.38 µm low in the air, so only high ice cloud is red: thin cirrus and contrails show red, and low water cloud shows blue or cyan.
- **0.6 µm visible:** 0.5 km under the satellite, its finest band.
- **10.5 µm infrared:** 1 km under the satellite. EUMETView's grey scale, where cold is light, so high cloud is the brightest. It is stretched in one way for all maps: its 1st percentile over the maps' pictures is black, and its 99.9th is white.
- Each picture was fetched for the page's box on a north-up latitude-longitude grid of about 500 m (`satellite/meteosat_wms.py` in the project's code), then resampled to the page's grid (bilinear).
- **No correction for height (parallax):** each pixel is drawn where the satellite's line of sight meets the ground. Over the middle of the map, Meteosat-12 shows a cloud 9.13 km up about 9 km to the north, and a cloud 11 km up about 11 km. The same cloud therefore lies that far apart on the satellite picture and on the camera map.
- **Pixel size here:** 0.5 × 0.75 km in the 0.6 µm band, and 1.0 × 1.5 km in the others.
- GOES-East sees this area only at the edge of its view: it stands 2.5° above the horizon here, against 45° for Meteosat-12. A cloud at cruise height would show some 200 km or more from its place, so this page does not use GOES.

## Limits

- The pictures of one map come from up to 200 s before or after its time. A cloud moves several kilometres in that time.
- A picture's time is the camera's Last-Modified time less its measured delay, as the camera records give it. It is not checked against the aircraft here.
- One fixed height for the whole day is a first pass. This day had at least two layers: fog and low cloud inland and over the islands, and cirrus with contrails near cruise height.
- The camera calibrations come from the worldscope camera records (release-2026-11-02).

Pictures: AVAMET (Associació Valenciana de Meteorologia) webcams, Calar Alto Observatory, AllSky7, Balears Meteo, Observatorio Vallbona, and the weather stations of Almoster, Banyeres del Penedès and La Sénia; please do not redistribute. Aircraft: [adsb.fi](https://adsb.fi) open data. Cloud bases: airport reports (METAR) from the NOAA Aviation Weather Center. Satellite: contains modified EUMETSAT Meteosat product 2026 (EUMETView; CC BY 4.0).
