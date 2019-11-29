## D3 Update pattern
An update pattern is used to put new data in existing DOM elements. D3 checks if there are any DOM elements it can reuse with new data. If your new data requires you to have a certain amount of extra DOM elements, D3 will append these elements and fill them up with the data. In case your new data consists of less data than before, D3 will remove old or unused elements. There are multiple ways to implement an update pattern. Below you can see how I've implemented an update pattern.

### In short
- Enter elements with data
- Update elements with new data
- Exit surplus of elements if required

## My implementation

### Enter
```javascript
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
```
This is the enter part of the update loop in my implementation. Before this part, I bound data to `circles` with ``.data(data)`. In this case my data array is also called "data". With `enter()` I tell D3 to make enough DOM elements for all the entries in the data I've bound to `circles`. I then append a `circle` element for every data entry. I give every circle a couple of attributes. In this case one for the X and Y coordinates to plot them on the correct spot of the chart. They go through the same projection as the chart to make sure the placement is correct.

I also give all circles an on-click event. This event triggers the update loop in its entirety by calling a function that loads up a different set of data to render.


### Update
```javascript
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
```

This is the update part of the update pattern in my implementation. The new data goes through this part of the update loop first, where the coordinates and the radius are changed if they need to be changed. There is a transition on both the coordinates and the radius, so that when the circle changes in any way, this transition is smooth.

### Exit
```javascript
// remove any surplus of circles    
        circles
            .exit().remove()
```

Lastly, the exit part of the update pattern in my implementation. After the data has been entered and updated if needed, it goes through the exit part of the update pattern. `.exit()` selects all the leftover DOM elements that don't have any data bound to them. You can do multiple things with this selection, but I choose to remove this selection with `.remove()` 