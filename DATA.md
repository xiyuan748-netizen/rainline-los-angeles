# Los Angeles geodata

The shipped data is an offline, metric game representation of the City of Los Angeles. It does not cover the whole county. The streets, boundary and building layers are independent public snapshots with different dates and survey accuracy.

- [City boundary, Los Angeles City Planning](https://services1.arcgis.com/tzwalEyxl2rpamKs/arcgis/rest/services/Los_Angeles_City_Boundary/FeatureServer/0). The source polygon covers approximately 1,238.6 square kilometres. The overview uses a simplified version.
- [Streets (Centerline), City of Los Angeles](https://maps.lacity.org/lahub/rest/services/Street_Information/MapServer/36). The import retrieved 85,208 unique AutoID records. Clipping and splitting at the boundary yielded 81,139 line parts. The network includes features of different status and is unsuitable for real-world navigation. Road widths are estimates based on designation. Lane paint, traffic, palm trees and signs are illustrative.
- [Countywide Building Outlines (2020), County of Los Angeles / LARIAC](https://www.arcgis.com/home/item.html?id=e6a1e375e12a4fe6849d896a26ec028a). [File geodatabase](https://apps.gis.lacounty.gov/static/hub/lariac_documents/LARIAC6/LARIAC6_Buildings_2020.gdb.zip). [County data terms](https://egis-lacounty.hub.arcgis.com/pages/terms-of-use). From the main 3,293,177-record layer, the import selected Building features by centroid within the boundary and split multipart geometry. The resulting 1,086,283 polygons retain interior rings. Eight parts have missing or unusable heights, displayed at 6 m. Generic procedural facades, roofs and storefronts do not assert actual occupants or appearance.

The runtime adds one illustrative 87.9 m connection on S Figueroa St across a gap between two aligned clipped segments. Both the visible street layer and the route planner use it to connect the harbor district with the main street network. The archived street snapshot remains unchanged. Store locations, graphics and interiors are fictional.

The ground unit is one metre. The reference origin is 6,484,000 E and 1,840,000 N in US survey feet, with the rendering Z axis pointing south. Street and boundary data use California State Plane zone 5 (EPSG:2229). Building data uses the NAD83(2011) realization (EPSG:6424) in the same zone and units. The importer uses the shared grid without datum adjustment. Coordinates are quantized to 0.1 m after simplification. Local coordinates are game-scale approximations and are not survey products. Vehicles, buildings, roads and characters use the same smoothed height field. Bridges and tunnels have no independent elevations.

The elevation source is the [USGS 3D Elevation Program, 1 arc-second DEM](https://www.usgs.gov/faqs/what-projection-horizontal-datum-vertical-datum-and-resolution-a-usgs-digital-elevation-model), tiles [N34W119](https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/current/n34w119/USGS_1_n34w119.tif) and [N35W119](https://prd-tnm.s3.amazonaws.com/StagedProducts/Elevation/1/TIFF/current/n35w119/USGS_1_n35w119.tif). The game reprojects and smooths a 32 m grid, discards negative heights, and uses bicubic interpolation for rendering. The 1793 by 2561 grid in `data/relief.bin` stores little-endian unsigned decimetres in rows starting at local (-43008, -36864). The stage lot is levelled locally. The Venice beach, waterline, wave motion, pier, lifeguard stations and race are illustrative. The DEM does not provide underwater bathymetry or a surveyed shoreline.

To regenerate the terrain separately, install rasterio and numpy and run `tools/terrain.py` by absolute path in a scratch directory. It downloads the two source tiles when absent and writes `data/relief.bin`.

The building index lists 4,605 occupied 512 m tiles. Each file contains little-endian 16-bit records with a height in decimetres, a ring count, and a point count followed by signed local X and Z decimetres for each ring. Nearby blocks load as the player moves.

AIR 07 uses ten roof locations selected from the building polygons. The landing platforms, equipment, roof finishes, street vegetation and passenger routes are procedural or authored for the game. Aerial distance models approximate the footprints with oriented boxes and reuse the road and elevation data. The air map measures straight-line distances. Street navigation uses the road network.

To reproduce the data, use a scratch working directory with an empty `data/` folder and an extracted copy of the county geodatabase. Install Python packages requests, pyogrio, pyproj, numpy and shapely. Run the scripts by absolute path in this order: tools/fetch.py, tools/roads.py, tools/buildings.py. The source services can change. Check counts and dates before replacing an existing snapshot. The application requires no Python GIS dependencies to play.


## Cab lane conflicts

Run `node tools/cab-lanes.mjs` after replacing streets, building tiles or cab lane widths. It generates `data/cab-lanes.json` locally. Each entry identifies one direction of a segment in the flattened game road data. Even indices follow the source line and odd indices travel in reverse. The tool samples the offset lane at intervals of up to 1.25 m with a 1.29 m clearance radius. The Goldline route worker adds a cost to overlapping lanes so it can prefer a detour. This check covers static polygons. Turning paths, temporary obstacles, pickup points and curb access still depend on the live scene.

## Rooftop courses

The three sports routes use local street coordinates in metres. Their building collisions come from the streamed tiles and the same floor elevations used by the city renderer. The ladder placements, equipment and routes are fictional. After replacing the street, elevation or building data, run `node --test parkour.test.mjs` to check the starts, roof gaps, gates and finish lines. A changed roof profile may require editing the authored offsets in `parkour.mjs`.

## Echo Park Lake

The shoreline comes from the [U.S. Census Bureau 2024 TIGER/Line Area Water layer for Los Angeles County](https://www2.census.gov/geo/tiger/TIGER2024/AREAWATER/tl_2024_06037_areawater.zip). The source record with HYDROID 1101584238295 has the name “Shore Reservoir”. The selection uses the polygon's position between Glendale Boulevard, Park Avenue, Echo Park Avenue and Bellevue Avenue, as described in the [city park reference](https://cityclerk.lacity.org/onlinedocs/2017/17-1337_misc_01-05-2018.pdf#page=35).

Run `python3 tools/echo.py /path/to/tl_2024_06037_areawater.zip` with NumPy, Pyogrio, PyProj and Shapely 2 installed to regenerate `echo-shore.mjs`. The extractor projects the exterior to EPSG:2229, converts to local meters, simplifies at 0.72 m and rounds to 0.1 m. The shipped 50-vertex ring covers about 58,810 m². The renderer, map, collision checks and route planner share this ring offline.

The lake surface is set to a game elevation of 117.45 m with a blended bank. The terrace, west pier, fountain, foliage, boats and wildlife are original scenery. Their placement and scale are artistic approximations.

## Residential streets and Pacific Daily

The local street centerlines, terrain and footprint tiles also drive the residential scenery. The game estimates which low buildings can support a porch from their dimensions, nearby street width, orientation, slope and setback. A footprint seed selects a facade, yard and three-digit game number. The architectural details, garden boundaries, house numbers, occupants and newsstands are fictional. The scenery makes no claim about actual residential use, property boundaries or addresses.

The three shifts in `news.mjs` refer to segments in the shipped road snapshot by name and projected start coordinates. Delivery offsets are measured in meters along each segment. Run `node --test news.test.mjs` after rebuilding any road, terrain or building data to check the street matches, door order, approach clearance and scoring. If a segment changes, update the corresponding route anchors and offsets together.

## Curbside traffic

The game generates parallel parking from the names, widths and projected endpoints of local street segments. The placement algorithm skips narrow roads, junctions, nearby buildings, the original downtown convertible and the B7 path. Position, model and finish come from deterministic seeds. The map lists local vehicles as gameplay destinations. These spaces and their availability are fictional.

Run `node --test lowride.test.mjs` after replacing the road or building data. The checks use the nine district centers and sample the complete B7 loop.

## Mount Lee

The hillside letters are original procedural geometry. The sign center uses the [published Hollywood Sign coordinates](https://en.wikipedia.org/wiki/Hollywood_Sign) projected into the local grid. The [Hollywood Sign Trust](https://www.hollywoodsign.org/news-updates/september-2022) describes the 45-foot letters. The game rounds this height to 13.72 meters. Letter shapes, spacing, supports, lighting, mast and the fit to the sampled hillside are approximate.

The foothill vegetation, paths, viewpoint, launch site, flight course, simulated wind and landing field are designed for play. They convey no real-world trail access or flight information. The scene uses the same offline terrain, roads and building shapes as the city. Test with `node --test ridge.test.mjs` after a data refresh. Check both manual and assisted routes, target clearance, accessibility from the street and vegetation exclusions.

## Venice cycling trail

The 1.73 km cycling trail, four TIDE kiosks, court locations and race gates are original gameplay features placed in the local coastal coordinate frame. They do not represent surveyed paths, real rental businesses or directions. The trail uses the same curve in the ground surface, aerial tiles, minimap and riding simulation. Bicycles, riders, volleyball scenes and storefront props are generated locally.

After changing the coastal data, run `node --test cycle.test.mjs transit.test.mjs` to check clearance, access, race timing, traffic and zero-duration travel updates. Inspect the kiosk approaches and beach crossings in free ride as well.

## Venice 21

The eight volleyball courts share the coastal coordinate system, terrain samples and boundaries used by the cycling trail. The pavilion near the skate park uses the existing nine-vertex footprint in tile `-39_14` and its stored height. The fictional club identity, murals, palms, roof sign and façade details are original art. The courts, match lighting, opponents, scoring and prizes are game features.

After refreshing the map, run `node --test volley.test.mjs cycle.test.mjs`. Verify the pavilion selector in `strand.js` against the decoded tile. Check both mural faces and the roof sign from court 4, then inspect ground clearance along the coastal path. Check a night match, return to free roam, and confirm the match lighting and temporary props have cleared.

## APEX 17

Dispatch uses the local road graph, building footprints and shoreline check. The stranded cars, service crews, mobile repair bays and prices are fictional. Route planning reads footprint tiles before rendering and samples the truck footprint along potential paths. Traffic signals use the street simulation clock. The two temporary bays reserve space in the curb parking system until the loan truck is returned.

After a map change, run `node --test recovery.test.mjs`. Check rear axle clearance, fifteen downtown dispatches, opposing turns, queue braking and persisted rewards. Drive successive calls with traffic enabled, check K during winching and confirm that Q restores free roam without leaving a truck or reserved curb spaces.
