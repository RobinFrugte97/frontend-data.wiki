## Ideas

One idea of adding interaction is adding a zoom option to the map, to explore the data on the map. The idea is that you can click on one of the data circles and zoom in on that particulair circle. You can then see where exactly the data comes from on the map.

## Implemented

### Narrow down to cities

```javascript
.on("click", function(d){
                narrower(d, projection)
            })
```
This is an on-click listener. It listens to a click on a region circle. If a circle is clicked, a function is called to narrow down within that region.

```javascript
function narrower(d, projection) {
    console.log(d)
    let cityData = d.cities
    console.log(cityData);
    drawRegionCircles(cityData, projection)
    regionLabel(d)
}
```
This function loads the new data from a selected region to be updated in the visualisation. This function also calls a function that updates the current region on screen for the user.

```javascript
function regionLabel(d) {
    let regionLabel = d3.select("h2")
    regionLabel
        .text("Objecten in " + d.province)
}
```

This function updates the text on the screen to represent the selected region. This is feedback for the user.

### Zooming

You can zoom in on the chart to get a clearer image.

```javascript
let zoom = d3.zoom()
    .scaleExtent([1 / 2, 3])
    .on("zoom", zoomed)

function zoomed() {
    let chartContainer = d3.select("#mainG")    
    chartContainer.attr('transform', 'translate(' +d3.event.transform.x+', '+d3.event.transform.y+') scale('+d3.event.transform.k+')');
    adjustCirclesToZoomLevel(d3.event.transform.k);
};
```

This zoom function adjusts the scale and position of the chart when zooming.

```javascript
function adjustCirclesToZoomLevel(zoomLevel) {
    let scale = d3.scaleLinear().domain([5, 175]).range([0, 1])
    let g = d3.select("g")
    g.selectAll('circle')
        .attr('r', d => {
            if (scale(d.objects * 2 /zoomLevel) > 200) {
                return 50
            } else if (scale(d.objects * 2 /zoomLevel) < 1) {
                return 5
            } else {
                return scale(d.objects * 2 / zoomLevel)
            }
        })
        .style("stroke-width", .3 / zoomLevel+"em")
}
```

To ensure the circles stay the correct size, this function adjusts them when zooming. It calculates the radius based on the zoomlevel of the chart.