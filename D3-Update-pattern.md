## D3 Update pattern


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

### Exit
```javascript
// remove any surplus of circles    
        circles
            .exit().remove()
```
