## Extreme values in the visualisation

I prevent extreme values from ruining the visualisation by limiting the size of the circles. The are minimum and maximum values for the radius of all the circles.

```javascript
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

To show this to the user, I made a legend.

![](https://github.com/RobinFrugte97/frontend-data/blob/master/src/images/legend.png)

One of the things you can see in the legend is the circle size for everything with more than 3000 objects. This is the limit to catch any outliers in my case.