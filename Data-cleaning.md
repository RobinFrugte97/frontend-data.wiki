## Cleaning my data with Reduce

### My old data

![](https://github.com/RobinFrugte97/frontend-data/blob/master/src/images/oldData.png)

The old data is very unorganized. I wanted to have a list of all regions, without duplicates, and a list of all the cities within each region.

### The function

```javascript
function reMap(data) {
    return data.reduce((provinces, entry) => {
        const citiesObject = {
            name: entry.cityName,
            lat: Number(entry.latCity),
            long: Number(entry.longCity),
            objects: Number(entry.choCount)
        }
        const defaultObject = {
            province: entry.provinceName, 
            cities: [citiesObject], 
            lat: Number(entry.latProv), 
            long: Number(entry.longProv),
            objects: citiesObject.objects
        }
        const foundObject = provinces.find(item => {
            return item.province === entry.provinceName
        })
        if (!foundObject) {
            provinces.push(defaultObject)
        } else {
            foundObject.cities.push(citiesObject)
            foundObject.objects += citiesObject.objects
        }

        return provinces
    }, [])
}
```
Using reduce I'm putting my old data in new object templates. Reduce adds all cities of the same region to the same array within that region object. It check if the region is already in the new data, if so, add the cities to the existing one, if not, add it to the new array.


### New data

After remapping the data with the reduce method, the data now looks like this:

![](https://github.com/RobinFrugte97/frontend-data/blob/master/src/images/remappedData.png)