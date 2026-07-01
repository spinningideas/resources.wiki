Below is information on Geography related tools and datasets to aid efforts to produce solutions that have some form of map or geography related aspect

# Lists and Curated Resources

- https://github.com/sacridini/Awesome-Geospatial

## Tools

- https://maphub.net/
- https://mapshaper.org/ (good editor)
- https://mapbox.com (awesome editor and data set management - has paid element)
- https://mapsvg.com/maps

## Geo Json

- https://geo-json.com/
- https://github.com/tmcw/awesome-geojson
- http://geojson.tools/
- http://geojson.io/

## Geo Coding

- https://www.latlong.net/

## Wide-Area Motion Imagery (WAMI)

Wide-Area Motion Imagery (WAMI) is an airborne persistent surveillance technology that captures continuous video over city-sized areas (kilometers in diameter). Unlike standard drone cameras, WAMI tracks every moving vehicle and person in its entire field of view, archiving the data for real-time and forensic "time machine"

- https://en.wikipedia.org/wiki/Wide-area_motion_imagery

### Historical Programs

- **ARGUS-IS** - DARPA + BAE Systems - 2007–2010, public demo around 2013, operationally transitioned around 2014.
- **Gorgon Stare Increment 2** - US Air Force + Sierra Nevada Corporation, using ARGUS-derived tech - 2011–2014.
- **AWARE / AWARE-2** - DARPA + Duke University consortium - roughly 2009–2013.
- **MOIRE** - DARPA + Ball Aerospace - roughly 2010–2013, space-based real-time imaging concept.
- **Persistics** - Lawrence Livermore National Laboratory - around 2011, video compression / tracking / exploitation pipeline.
- **Persistent Surveillance Systems / HawkEye** — PSS, Ross McNutt — 2006–2021+, city-wide airborne surveillance used in places like Baltimore.

# 3D Gaussian Splatting

3D Gaussian Splatting (3DGS) is a rasterization technique for real-time radiance field rendering, introduced by Kerbl et al. at INRIA (SIGGRAPH 2023 Best Paper). It represents scenes as millions of 3D Gaussians (ellipsoids) with properties like position, opacity, anisotropic covariance, and spherical harmonics for view-dependent color. Unlike NeRFs, 3DGS avoids neural networks — scenes are optimized directly and rendered via GPU-based splatting/rasterization, achieving 100+ fps at 1080p. This makes it especially powerful for geospatial applications: photorealistic 3D captures of real-world locations that can be streamed and rendered in web browsers.

## Sources

- https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/ — Official project page (INRIA)
- https://dl.acm.org/doi/10.1145/3592433 — ACM Transactions on Graphics paper
- https://youtu.be/T_kXY43VZnk — SIGGRAPH 2023 presentation video
- https://www.inria.fr/en/creating-stunning-real-time-3d-scenes-breakthrough-3d-gaussian-splatting — INRIA article on the breakthrough
- https://github.com/graphdeco-inria/gaussian-splatting — Official reference implementation (CUDA, non-commercial license)
- Peter Aldhous (JOURNALIST BUZZFEED NEWS) - https://www.buzzfeed.com/ca/tag/aerial-surveillance
- https://www.youtube.com/watch?v=cWbBsfwtCIo — 
Bilawal Sidhu video on aerial surveillance
- 3D Gaussian Splatting Explained (Bilawal Sidhu deep dive): https://www.youtube.com/watch?v=3D-GS4DdJ0k

## Open Standards

- https://www.khronos.org/news/press/gltf-gaussian-splatting-press-release — Khronos glTF Gaussian Splatting Extension (Feb 2026)
- https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_gaussian_splatting/README.md — KHR_gaussian_splatting extension spec
- https://www.ogc.org/blog-article/ogc-khronos-and-geospatial-leaders-add-3d-gaussian-splats-to-the-gltf-asset-standard/ — OGC + Khronos collaboration announcement
- The extension standardizes Gaussian splat storage in glTF as point primitives with attributes, enabling cross-platform interoperability. Collaborators include Khronos, OGC, Esri, Niantic Spatial, and Cesium.

## Solution Providers

### Capture & Processing Platforms

- **Polycam** — https://poly.cam/ — Cross-platform (iOS, Android, web) AI 3D capture with Gaussian Splatting, LiDAR, and photogrammetry. Cloud processing, floor plans, drone mapping. Free tier + Pro ($20/mo) + Business ($400/yr).
- **Polycam Gaussian Splatting** — https://poly.cam/tools/gaussian-splatting — Dedicated GS tool with editing suite, mesh export, video-to-GS
- **Luma AI** — https://lumalabs.ai/ — Cloud-based 3D capture from video/photo sets. Best visual quality among consumer tools, <1 min processing. Free tier with unlimited captures. API available.
- **Postshot** — https://postshot.jangafox.com/ — Windows desktop app by JangaFX/Jawset. Local GPU processing (RTX 3060+ recommended), full control over training parameters. Exports `.ply`, `.splat`, `.ksplat`. Best for quality-focused users.
- **Splatica** — https://splatica.com/ — Physical AI infrastructure company (London, 2025). Partners with Insta360 for 360-to-3DGS pipeline.
- **Cesium ion** — https://cesium.com/ion — End-to-end pipeline: upload photos → automatic reconstruction as mesh, point cloud, or 3D Gaussian splats with LOD. Georeferenced output via REST APIs or web UI.

### Web Rendering Engines & Viewers

- **PlayCanvas / SuperSplat** — https://playcanvas.com/products/supersplat — #1 platform for publishing 3DGS. Browser-based editor (9K+ GitHub stars), SOG format compression (15-20x smaller than PLY). MIT licensed. WebGL/WebGPU engine.
- **PlayCanvas Engine** — https://playcanvas.com/ — Open-source WebGL/WebGPU engine with first-class GS support via GSplat assets/components
- **CesiumJS** — https://cesium.com/ — 3D Gaussian splat tilesets with hierarchical LOD via 3D Tiles. Specialized shaders + WebAssembly sorting. Georeferenced splats combined with global terrain/3D Tiles datasets.
- **Niantic Spatial** — https://lightship.dev/ — SPZ compressed splat format (90% size reduction vs PLY). Spatial intelligence platform.

## Solution Building

### JavaScript / Web Libraries

- **GaussianSplats3D** — https://github.com/mkkellogg/GaussianSplats3D — Three.js-based 3DGS renderer. Supports `.ply`, `.splat`, `.ksplat` files. WebXR support, 1st/2nd degree spherical harmonics, drop-in `DropInViewer` component. NPM: `@mkkellogg/gaussian-splats-3d`
- **gsplat.js** — https://github.com/huggingface/gsplat.js — Hugging Face's JavaScript GS library. Three.js-like API for Gaussian Splatting. MIT licensed. Live demo: https://huggingface.co/spaces/dylanebert/igf
- **antimatter15/splat** — https://github.com/antimatter15/splat — Lightweight WebGL 1.0 viewer, no dependencies. 3K+ stars. Progressive loading, drag-and-drop `.ply` conversion. Live demo: https://antimatter15.com/splat/
- **spark.js** — https://github.com/sparkjsdev/spark — Advanced 3DGS renderer for Three.js. Used by maplibre-gl-splat and 3D Tiles renderer plugins.
- **@zappar/three-gaussian-splat** — https://github.com/zappar-xr/three-gaussian-splat — Three.js GS rendering with masking sphere/plane support. NPM: `@zappar/three-gaussian-splat`
- **dvt3d/splat-mesh** — https://github.com/dvt3d/splat-mesh — High-performance Three.js mesh-based splatting. GPU texture packing, instanced rendering, WebWorker sorting. Supports PLY, SOG, SPLAT, SPZ formats.
- **gle-gs3d** — https://github.com/guyettinger/gle-gs3d — TypeScript port of GaussianSplats3D for Three.js

### Geospatial Integration (Maps + Splats)

- **maplibre-gl-splat** — https://github.com/opengeos/maplibre-gl-splat — MapLibre GL JS plugin for visualizing 3D Gaussian Splats on maps. Georeferenced splats at real-world coordinates. Supports `.splat`, `.ply`, `.spz`, `.ksplat`, `.sog`. React support. NPM: `maplibre-gl-splat`
- **3D-Tiles-RendererJS-3DGS-Plugin** — https://github.com/WilliamLiu-1997/3D-Tiles-RendererJS-3DGS-Plugin — Gaussian splat tile plugin for 3d-tiles-renderer. Streams GS content in Three.js via SparkJS. Supports glTF/GLB tiles with `KHR_gaussian_splatting` + SPZ compression. Works with ArcGIS World Imagery globe.
- **3DGS-PLY-3DTiles-Converter** — https://github.com/WilliamLiu-1997/3DGS-PLY-3DTiles-Converter — Convert PLY-format 3DGS data to 3D Tiles for streaming
- **CesiumJS** — https://github.com/CesiumGS/cesium — Native 3DGS tileset support with LOD, WebAssembly sorting, georeferenced streaming. Combine with Google Photorealistic 3D Tiles or Cesium World Terrain.
- **Cesium for Unreal** — https://github.com/CesiumGS/cesium-unreal — 3DGS tileset streaming in Unreal Engine

### Training Frameworks (Python / CUDA)

- **gsplat** — https://github.com/nerfstudio-project/gsplat — Open-source CUDA-accelerated GS rasterization library (Apache 2.0). 4x less GPU memory, 15% less training time vs original. 5.3K+ stars. Published in JMLR.
- **Nerfstudio (Splatfacto)** — https://github.com/nerfstudio-project/nerfstudio — Open-source framework for neural rendering. `ns-train splatfacto` command. Uses gsplat backend. Interactive web viewer during training.
- **Official INRIA implementation** — https://github.com/graphdeco-inria/gaussian-splatting — Reference implementation (non-commercial license)

### Splat File Formats

| Format | Extension | Description |
|--------|-----------|-------------|
| PLY | `.ply` | Standard point cloud format with splat data (uncompressed) |
| Splat | `.splat` | Standard Gaussian splat format (stripped down) |
| KSplat | `.ksplat` | Compressed format from GaussianSplats3D |
| SPZ | `.spz` | Niantic compressed format (90% reduction vs PLY) |
| SOG | `.sog` | PlayCanvas Spatially Ordered Gaussians (15-20x compression vs PLY) |
| glTF+KHR | `.gltf`/`.glb` | Khronos standard with `KHR_gaussian_splatting` extension |

### Browser-Based Editing & Conversion

- **SuperSplat Editor** — https://superspl.at/editor — Free, open-source browser editor for inspecting, editing, optimizing, and publishing splats. Selection tools (rect, brush, lasso, sphere), color/opacity editing, SOG export. 9K+ GitHub stars.
- **SuperSplat Convert** — https://superspl.at/convert — Browser frontend for splat-transform CLI: convert formats, transform, filter
- **splat-transform** — https://github.com/playcanvas/splat-transform — Open-source CLI for converting splat formats (PLY, SPLAT, SOG, SPZ)

## Data Sets

NOTE: The data linked to below may be inaccurate, incomplete, or just plain wrong. As always, critically examine the data you are using, look at what organisation produced it and what agenda they may have, and beware that there are disputes over some of the data (particularly country boundaries).

### Open Source

- https://www.back4app.com/database/back4app/list-of-all-continents-countries-cities
- http://geojson.xyz/
- https://www.naturalearthdata.com/downloads/110m-physical-vectors/
- https://geojson-maps.ash.ms/
- https://github.com/tmcw/awesome-geojson#data
- http://freegisdata.rtwilson.com/ 
- https://www.citypopulation.de/ - great source of data (see also http://world.bymap.org/)
- https://catalog.data.gov/dataset?res_format=GeoJSON
- https://www.geonames.org/datasources/ (good list of data sources)
- https://github.com/factbook/factbook.json - published by the Central Intelligence Agency (CIA) offers free country profiles in the public domain
- https://github.com/THarns/USjsonListCreator -JSON list of US counties, states with their population
- https://overturemaps.org/ + https://docs.overturemaps.org/getting-data/

### Commercial

- https://data.world/datasets/geodata
- https://exploratory.io/map
- https://simplemaps.com/data
- https://datahub.io/collections/geojson
- https://mapsvg.com/maps/usa-all-counties

### Continents

- https://raw.githubusercontent.com/deldersveld/topojson/master/world-continents.json
- https://medium.com/@david.reed.c/advanced-map-making-7165f7497540
- http://bl.ocks.org/piwodlaiwo/80a420f37e1c110c8d1a025d9080b5ae
- http://bl.ocks.org/piwodlaiwo/c0e10c375a7704f18b1bc813bc5eeddb

### Countries

 See https://gis.stackexchange.com/questions/1047/seeking-full-list-of-iso-alpha-2-and-iso-alpha-3-country-codes

- https://github.com/johan/world.geo.json/blob/master/countries.geo.json - (low res)
- https://github.com/stefanocudini/geojson-resources/blob/master/world.json - (low res - 224k)
- https://github.com/datasets/geo-countries/blob/master/data/countries.geojson (high res - 23 MB)
- https://github.com/annexare/Countries/blob/master/data/countries.json
- https://github.com/mledoze/countries/tree/master/data

### States/Provinces

- http://geojson.io/#map=3/52.19/-119.38 (US States)
- https://gist.github.com/mindplay-dk/4755200
- https://github.com/substack/provinces/blob/master/provinces.json
- https://en.wikipedia.org/wiki/ISO_3166-2
- https://www.in.gov/dor/files/4163-foreign-state-province-codes.pdf
- https://mapsvg.com/maps/usa-all-counties

### Metro Areas

The OMB defines a Metropolitan Statistical Area as one or more adjacent counties, or county equivalents, that have at least one urban core area of at least 50,000 population, plus adjacent territory that has a high degree of social and economic integration with the core as measured by the commuting tie.

Categories of CBSAs are: Metropolitan Statistical Areas, based on urbanized areas of 50,000 or more

Micropolitan Statistical Areas, based on urban clusters of at least 10,000 population but less than 50,000. 

MSA = area with one city >50000
CSBA = core based statistical area

- https://vividmaps.com/map-of-largest-metropolitan-areas/
- https://neighborhoodnexus.org/case-studies/100-metros-dashboard/

#### Data 

- https://en.wikipedia.org/wiki/List_of_metropolitan_statistical_areas
- https://catalog.data.gov/dataset/tiger-line-shapefile-2019-nation-u-s-current-metropolitan-statistical-area-micropolitan-statist
- https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-geodatabase-file.html


### Zip Codes

- https://github.com/OpenDataDE/State-zip-code-GeoJSON
- https://www.huduser.gov/portal/datasets/usps_crosswalk.html

### Global Cities

There are about 100 cities in the world with more than 500k inhabitants:

- X-Large 2.5M+ (21)
- Large 1M - 2.5M (32)
- Medium 500K - 1M (47)
- Small 50K - 500K (???)

There are more than 4000 cities with more than 100k inhabitants:

- https://brilliantmaps.com/4037-100000-person-cities/
- http://fingolas.carto.com/viz/5b9a0e5c-ba27-11e4-9fc4-0e0c41326911/public_map
- https://datahub.io/core/world-cities
- https://github.com/lutangar/cities.json

Here are maps of these cities

- https://public.opendatasoft.com/explore/dataset/worldcitiespop/api/?disjunctive.country

- https://public.opendatasoft.com/explore/dataset/worldcitiespop/export/?disjunctive.country&sort=population&dataChart=eyJxdWVyaWVzIjpbeyJjaGFydHMiOlt7InR5cGUiOiJsaW5lIiwiZnVuYyI6Ik1BWCIsInlBeGlzIjoicG9wdWxhdGlvbiIsInNjaWVudGlmaWNEaXNwbGF5Ijp0cnVlLCJjb2xvciI6IiMyQzNGNTYifV0sInhBeGlzIjoiY291bnRyeSIsIm1heHBvaW50cyI6MjAwLCJzb3J0IjoiIiwiY29uZmlnIjp7ImRhdGFzZXQiOiJ3b3JsZGNpdGllc3BvcCIsIm9wdGlvbnMiOnsiZGlzanVuY3RpdmUuY291bnRyeSI6dHJ1ZSwic29ydCI6InBvcHVsYXRpb24ifX19XSwidGltZXNjYWxlIjoiIiwiZGlzcGxheUxlZ2VuZCI6dHJ1ZSwiYWxpZ25Nb250aCI6dHJ1ZX0%3D

- http://download.geonames.org/export/dump/

- https://github.com/nvkelso/natural-earth-vector/blob/master/geojson/ne_10m_populated_places.geojson

- https://public.opendatasoft.com/explore/dataset/1000-largest-us-cities-by-population-with-geographic-coordinates/table/?sort=-rank

### United States Cities/Geographies

- https://mapsvg.com/maps

- https://www.data.gov/open-gov/
 
- https://en.wikipedia.org/wiki/List_of_United_States_cities_by_population

- [Wikipedia REST API Example for Chicago](https://en.wikipedia.org/api/rest_v1/page/summary/Chicago)
 
- https://simplemaps.com/data/us-cities
 
- https://www.biggestuscities.com/
  
- https://catalog.data.gov/dataset

- https://github.com/uscensusbureau/citysdk

## Accuracy

Most scenarios in which GeoJSON is useful (i.e. web-related applications) do not require survey-grade precision (eg 7+ digits). Trimming the precision of coordinates can greatly reduce file size, while removing the appearance of fake high precision.

https://gis.stackexchange.com/questions/8650/measuring-accuracy-of-latitude-and-longitude/8674#8674

| decimal places | degrees | distance |
|---|---|---|
| 0  | 1.0  | 111&nbsp;km  |
| 1 | 0.1 |  11.1&nbsp;km  |
| 2 | 0.01 | 1.11&nbsp;km  |
| 3 |  0.001 |  111 m |
| 4 |  0.0001 |  11.1 m |
| 5 | 0.00001 |  1.11 m |
| 6 | 0.000001 |  0.111 m |
| 7 |  0.000001 |  1.11&nbsp;cm |
| 8 | 0.00000001 | 1.11&nbsp;mm  |