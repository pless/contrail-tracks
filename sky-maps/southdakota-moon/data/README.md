# South Dakota sky maps by moonlight, 2 December 2026: the data

These are the files of the page <https://pless.github.io/contrail-tracks/sky-maps/southdakota-moon/>.
Robert Pless, George Washington University. They are shared for discussion. Please do not redistribute the pictures.

## What the page shows

- The same 146 calibrated webcams as the day page look up at the night sky after moonrise. They are 145 cameras of the South Dakota Mesonet (South Dakota State University) and 1 KELOLAND webcam.
- The moon is 39% full, waning, and climbs to about 42°. The capture runs from 07:33 to 12:33 UTC, and the page has one map every 5 minutes (61 maps). The end of the capture is in nautical twilight.
- Each map puts the sky on one level surface:
  - at 11 km, as assumed;
  - at 10.74 km, the height where the cameras agree best.
- Each point comes from the camera that sees it most steeply, 25° or more from the moon. Each picture is divided by its camera's clear sky (the 25th percentile over the night). The true-colour maps are brightened 3 times.
- A menu puts a satellite picture over the map, from GOES-East or GOES-West (added on 4 December 2026). It shows the 10.3 µm infrared, where cold high cloud shows white, or the difference of two infrared bands (10.3 − 12.3 µm), where thin ice cloud and contrails show bright. Both work at night. A slider blends the picture with the camera map.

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
| `index.html` | The page. All its numbers are also in `frames.json`. |
| `frames/HHMM.webp`, `frames/HHMM_true.webp` | The map at 11 km at HH:MM UTC: brightness against clear sky, and true colour. One pixel is one cell of 250 m, north is up. `frames.json` gives the corners (`extent_lon_lat`: west, east, south, north). |
| `frames/HHMM_layer.webp`, `frames/HHMM_layer_true.webp` | The same map at 10.74 km. The corners are under `layer.extent_lon_lat`. |
| `frames/<scan>_east_<kind>.webp`, `frames/<scan>_west_<kind>.webp` | The GOES-East (GOES-19) and GOES-West (GOES-18) scan nearest each map. `<scan>` is the scan start (UTC), and `<kind>` is `ir` (10.3 µm) or `btd` (10.3 − 12.3 µm). North up, 500 m a pixel, transparent where the satellite has no data. `frames.json` gives the corners under `goes.extent_lon_lat` and the picture of each map under `goes.files`. |
| `frames.json` | Each map's time, cameras and coverage; borders; camera sites; the height fit (`layer`); the satellite pictures (`goes`). |
| `sky.mp4`, `sky_layer.mp4` | The maps as movies, at 11 km and at 10.74 km. |
| `data/layer_lineopen.json` | The height fit of the page. |
| `data/layer_*_cmp.json` | The comparison of the star filters (`layer_cmp.json`: no filter). |

## Limits

- The pictures of one map have release times within 31 s of the map's time (17 s in the median map). But their real capture times are uncertain by up to about 2 minutes, which blurs the agreement.
- Moonlight is faint, and near moonrise and dawn the sky brightness changes fast.
- The camera calibrations come from the worldscope camera records (release-2026-11-02).

Pictures: SD Mesonet (South Dakota State University) and KELOLAND webcams; please do not redistribute. Satellite: NOAA GOES-19 and GOES-18 ABI, from NOAA's public archive.
