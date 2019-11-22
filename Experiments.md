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