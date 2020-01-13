Below is information on Geography related tools and datasets to aid efforts to produce solutions that have some form of map or geography related aspect

## Accuracy

Remove meaningless precision from your GeoJSON. If your coordinates go out to 7+ digits, you are probably misrepresenting your data. Most scenarios in which GeoJSON is useful (i.e. web-related applications) do not require survey-grade precision, and a higher value is placed on a compact file size. Trimming the precision of coordinates can greatly reduce file size, while removing the appearance of fake high precision.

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

## Tools

- https://github.com/tmcw/awesome-geojson
- http://geojson.tools/
- http://geojson.io/

## Data Sets

- http://geojson.xyz/
- https://geojson-maps.ash.ms/
- https://github.com/tmcw/awesome-geojson#data
- https://exploratory.io/map
- https://data.world/datasets/geodata
- https://datahub.io/collections/geojson

### Continents

- https://raw.githubusercontent.com/deldersveld/topojson/master/world-continents.json
- https://medium.com/@david.reed.c/advanced-map-making-7165f7497540
- http://bl.ocks.org/piwodlaiwo/80a420f37e1c110c8d1a025d9080b5ae
- http://bl.ocks.org/piwodlaiwo/c0e10c375a7704f18b1bc813bc5eeddb

### Countries

- https://github.com/johan/world.geo.json/blob/master/countries.geo.json - (low res)
- https://github.com/stefanocudini/geojson-resources/blob/master/world.json - (low res - 224k)
- https://github.com/datasets/geo-countries/blob/master/data/countries.geojson (high res - 23 MB)
- https://github.com/annexare/Countries/blob/master/data/countries.json
- https://github.com/mledoze/countries/tree/master/data

### States/Provines

- http://geojson.io/#map=3/52.19/-119.38 (US States)

### Zip Codes

- https://github.com/OpenDataDE/State-zip-code-GeoJSON


### Cities in each country

- https://github.com/nvkelso/natural-earth-vector/blob/master/geojson/ne_10m_populated_places.geojson

- https://public.opendatasoft.com/explore/dataset/1000-largest-us-cities-by-population-with-geographic-coordinates/table/?sort=-rank

- https://public.opendatasoft.com/explore/dataset/worldcitiespop/api/?disjunctive.country

- https://public.opendatasoft.com/explore/dataset/worldcitiespop/export/?disjunctive.country&sort=population&dataChart=eyJxdWVyaWVzIjpbeyJjaGFydHMiOlt7InR5cGUiOiJsaW5lIiwiZnVuYyI6Ik1BWCIsInlBeGlzIjoicG9wdWxhdGlvbiIsInNjaWVudGlmaWNEaXNwbGF5Ijp0cnVlLCJjb2xvciI6IiMyQzNGNTYifV0sInhBeGlzIjoiY291bnRyeSIsIm1heHBvaW50cyI6MjAwLCJzb3J0IjoiIiwiY29uZmlnIjp7ImRhdGFzZXQiOiJ3b3JsZGNpdGllc3BvcCIsIm9wdGlvbnMiOnsiZGlzanVuY3RpdmUuY291bnRyeSI6dHJ1ZSwic29ydCI6InBvcHVsYXRpb24ifX19XSwidGltZXNjYWxlIjoiIiwiZGlzcGxheUxlZ2VuZCI6dHJ1ZSwiYWxpZ25Nb250aCI6dHJ1ZX0%3D

- http://download.geonames.org/export/dump/



