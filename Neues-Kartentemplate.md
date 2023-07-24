Example: Indicator 7575, based on template mappieGemeindenBSBL.js and geojson GemeindenBSBL_EPSG_2056.js resp. GemeindenBSBL_EPSG_2056.json


1) Create Geojson [NEW_NAME].json (replace [NEW_NAME] with a descriptive name) from SHP-File via e.g. FME. Make sure that:
- coordinates are in EPSG:2056 (LV95)
- file includes the "crs" and "hc-transform" elements (copy from existing examples)
- "properties" is structured this way, where GeoID is a unique ID for joins, GeoName is the name of the geographical entity and lon and lat are the centerpoint-coordinates in WGS84:

			"properties" : {
				"GeoID" : 2701,
				"GeoName" : "Basel",
				"lon" : 7.59464,
				"lat" : 47.55489
			}

- copy geojson-content to a JS-File named the same, but with extension ".js"
- add first row: "var geojson_[NEW_NAME] = " 
- add last row: "; var [NEW_NAME] = Highcharts.geojson(geojson_[NEW_NAME], 'map');"
- add to "createChartConfigs.js": "var geojson_[NEW_NAME] = JSON.parse(fs.readFileSync('geojson/[NEW_NAME].json'));"

3) copy an existing js-template (mappieGemeindenBSBL.js) and adapt it:
- beforeSeries: [ mapData: [NEW_NAME]