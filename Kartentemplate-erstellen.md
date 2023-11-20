Example: Indicator 7575, based on template mappieGemeindenBSBL.js and geojson GemeindenBSBL_EPSG_2056.js resp. GemeindenBSBL_EPSG_2056.json

## 1) Create Geojson:
- from SHP-File via e.g. FME (ask Björn. see e.g. ..\9_GIS\7_Datenprozessierung\FME\gemeindenBSBL_shapefile2geojson4highcharts.fmw)
- name it **NEW_NAME**.json (replace **NEW_NAME** with a descriptive name) 
- make sure that:
  - coordinates are in EPSG:2056 (LV95)
  - file includes the `crs` and `hc-transform` elements:

		"crs" : {
			"type" : "name",
			"properties" : {
				"name" : "EPSG:2056"
			}
		},
		"hc-transform": {
			"default": {
				"crs": "+proj=somerc +lat_0=46.95240555555556 +lon_0=7.439583333333333 +k_0=1 +x_0=2600000 +y_0=1200000 +ellps=bessel +towgs84=674.374,15.056,405.346,0,0,0,0 +units=m +no_defs"
			}
		},


  - `properties` is structured this way, where `GeoID` is a unique ID for joins, `GeoName` is the name of the geographical entity and `lon` and `lat` are the centerpoint-coordinates in WGS84:

			"properties" : {
				"GeoID" : 2701,
				"GeoName" : "Basel",
				"lon" : 7.59464,
				"lat" : 47.55489
			}

- copy geojson-content to a JS-File named the same, but with extension `.js`
  - add first row: `var geojson_**NEW_NAME** = ` 
  - add last row: `; var **NEW_NAME** = Highcharts.geojson(geojson_**NEW_NAME**, 'map');`
- to "createChartConfigs.js" add `var geojson_**NEW_NAME** = JSON.parse(fs.readFileSync('geojson/**NEW_NAME**.json'));` and three times `, geojson_**NEW_NAME**: geojson_**NEW_NAME**`
- to index.html, chart-dev.html, chart.html, chart-details.html add `<script src="geojson/**NEW_NAME**.js"></script>` 

## 2) copy an existing js-template (e.g. mappieGemeindenBSBL.js) and adapt it:
- in `beforeSeries:` change `mapData` and `data` (add -999 for each polygon). Do not touch `joinBy` and `keys`:

		beforeSeries: [
			{
			...
			"mapData": geojson_**NEW_NAME**,
			"joinBy": ['GeoID', 'GeoID'],
			"keys": ['GeoID', 'value'],
			...
			"data": [
				[2701, -999],
				[2702, -999],
				[2703, -999],
				[2761, -999],
				...
## 3) create TSV
- default tsv-structure: 
  - first column = `GeoID` (**name it that way for joining-reasons!**)
  - second column = choroplethe-data
  - third column = bubble-data

## 4) create JS-file (copy e.g. 7575.js) and adapt it:
- only adapt `data` if TSV-structure is different from default (see above):

		"data": {
			"seriesMapping": [
				{
					//1st series: y values from column 3
					y: 3
				},
				{
					//2nd series: use y values from column 2
					y: 2
				}
			]
		},

- in `series` adapt `mapData` and `name`: 

		"series": [
			{
				name: "Gemeinden", //use descriptiv name
				...
				mapData: geojson_**NEW_NAME**,
				...
				joinBy: ['GeoID', 'GeoID'],
				keys: ['GeoID', 'value'],
				...
			},

- change choroplethe `tooltip` if necessary:

			//choroplethe-tooltip
			tooltip: {
				//headerFormat: '<span style="color:{point.color}">\u25CF</span> <span style="font-size: 10px"> Leerwohnungsquote </span><br/>',
				pointFormatter: function () {
				return this.properties.GeoName + ': <b>' + Highcharts.numberFormat((this.value), 3) + '  </b><br/>';
			},

- adapt "charts", make sure the right series are selected. Also adapt legend settings etc. (more or less self-explaining):

		chart: {
			events: {
				load: function (e) {

					...

					var choroplethSeries = chart.series[1];
					var pieSizeSeries = chart.series[2];
					
					...

## 5) Make sure all changed files are in Master
Check with git-admin how to merge changed files to master branch (js-template, geoJSON (*.json & *.js), index.html, chart-dev.html, chart.html, chart-details.html, createChartConfigs.js)

Access-App: add new template to list of templates --> LC