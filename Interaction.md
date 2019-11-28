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