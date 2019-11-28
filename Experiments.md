## Transforming data
I wanted to transform my data with the `reduce` method. I want to make an entry in the data for every region I get from my SPARQL query and place all the underlying cities in an array inside their respective region.

I first tried reusing the structure of the old array of data. This was a big struggle. The array keys where the actual names of the region, which was not useful at all. It was a mess.

```javascript
    console.log(data);
    let newData = data.reduce((provinces, entry) => {  
        provinces[entry.provinceName] = provinces[entry.provinceName] || [{province: entry.provinceName, cities: [], lat: entry.latProv, long: entry.longProv}]
        provinces[entry.provinceName].push({
            city: entry.cityName,
            cityLat: entry.latCity,
            cityLong: entry.longCity
        })
        return provinces
    }, [])
    console.log(newData["Chûbu regio"][0])
    newData.forEach(region => region.map(regioEntry => {
        if (Object.keys(regioEntry)[0] !== 'province') {
            newData["Chûbu regio"][0].cities.push(regioEntry)
            console.log(regioEntry);
        }
    }))
    // newData = newData.reduce(() => {

    // })
    console.log(newData);
    
    return newData
```

Then Kris helped me formulate a much better and cleaner function. It constructs an entirely new array with objects from a template I wrote myself.

```javascript
function reMap(data) {
    return data.reduce((provinces, entry) => {
        // console.log(entry)
        console.log(provinces)
        const citiesObject = {
            name: entry.cityName,
            lat: entry.latCity,
            long: entry.longCity
        }
        const defaultObject = {
            province: entry.provinceName, 
            cities: [citiesObject], 
            lat: entry.latProv, 
            long: entry.longProv 
        }
        const foundObject = provinces.find(item => {
            return item.province === entry.provinceName
        })
        if (!foundObject) {
            provinces.push(defaultObject)
        } else {
            foundObject.cities.push(citiesObject)
        }

        return provinces
    }, [])
}
```

## Scaling circles

I tried to make it so that when you zoom in on the map, the circles stay about the same size. This way you can keep overview of the visualisation and the legend stays correct.

```javascript
// adjusts the circles to the zoomlevel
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

The same scale is used for the circles in the main draw function. Some hard coding is used to prevent the circles from being either too large, or too small. I divide the circle size by the current Zoomlevel, which works to a certain extend. I need to limit the zoom to prevent the circles from bugging out.

## Update pattern

```javascript
function drawRegionCircles(data, projection) {
    let scale = d3.scaleLinear().domain([5, 175]).range([0, 1])
    console.log("Drawing objects on the map..")
    let circles = d3.select("g").selectAll("circle")
            .data(data)
        // update any changes before continuing
        circles
            .transition()
            .attr("cx", function (d) { return projection([d.long, d.lat])[0] })
            .attr("cy", function (d) { return projection([d.long, d.lat])[1] })
            .attr("r", 0)
            .transition()
            .attr("r", d => {
                if (scale(d.objects * 2) > 150) {
                    return 50
                } else if (scale(d.objects * 2) < 1) {
                    return 5
                } else {
                    return scale(d.objects * 2)
                }
            })
        // enter the circles    
        circles.enter()
            .append("circle")
            .attr("cx", function (d) { return projection([d.long, d.lat])[0] })
            .attr("cy", function (d) { return projection([d.long, d.lat])[1] })
            .attr("r", d => {
                if (scale(d.objects * 2) > 150) {
                    return 50
                } else if (scale(d.objects * 2) < 1) {
                    return 5
                } else {
                    return scale(d.objects * 2)
                }
            })
            .on("click", function(d){
                narrower(d, projection)
            })
        // remove any surplus of circles    
        circles
            .exit().remove()
}
```
At first I was trying to separate the update part of the pattern in a separate function. I did not fully understand how the update pattern worked.