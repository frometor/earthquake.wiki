## available Components
1. pages:
 * home
 * about
 * contact

2. home components
 * controlComponent
 * chartComponent
    * createChart()
    * updateChart()
 * mapService creates Map 
   * initialize()

## Available Services
* ChartDataService
   * takes data from ErthquakeService and prepares data for chart.component
   * createData()
* EarthquakeService
   * uses earthquake.usgs.gov API to retrieve JSON file with Earthquakes
   * getEarthquakes()
* MapService
   * creates map with Layers and adds map to map div
   * initialize()
* MarkerControlservice
   * creates custom Icons and Popups for Markers and places markers on map
   * createIcons()
   * deleteIcons

## Routing
* Routing for Home, About and Contact Page 

## Lifecycle
ngOnInit()
home.component calls mapService to initialize Map.

onChange()
if user changes select value from control.component, control.component fires API call via earthquakeService. Result gets distributed to create new Marker and redraw Bar chart.

## Installation

* git clone https://github.com/frometor/earthquake.git
* cd earthquake
* npm install
* ng serve

## TODO
* css align of control.component, chart.component and Map
* markerControlService and (d3.js) chart.Component should use same color programatically