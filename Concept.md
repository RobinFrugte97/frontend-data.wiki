My concept for Frontend Data is to visualise all objects that originate from Japan. I'm going to build upon [the visualisation](https://github.com/RobinFrugte97/functional-programming) that I made for Functional Programming, but this time I'm going to add interactivity to the data visualisation. 

The main focus of this visualisation will be to show the amount of objects originating from a specific region. The idea is that you can zoom in on the specific regions, to get a more detailed visualisation of where in that region the objects originate from.

![](https://github.com/RobinFrugte97/frontend-data/blob/master/src/images/eersteSchets.jpg)

### Concept iteration

I ran into a problem whilst trying to get my data with SPARQL. Tokyo has the vast major of the Japanese objects. This would make for a very one-sided visualisation. So I started to brainstorm on a solution.

![](https://github.com/RobinFrugte97/frontend-data/blob/master/src/images/brainstorming.jpg)

I come up with a couple of solutions:
- I could make a filter function that shows a state without Tokyo in it. This would give a better perspective.
- I could pick a different country that has a better balance.
- I could set a maximum scale to the circles so that Tokyo would not be abnormally large respectively.

![](https://github.com/RobinFrugte97/frontend-data/blob/master/src/images/dataResult.png)

This is the data I'm getting from my SPARQL query. It consists of:
- All regions with objects in Japan
- The geocoordinates of the region
- The amount of objects in that region
- All cities withing on of these regions with objects
- Geocoordinates of the cities
- Amount of objects in the cities

## Finished project after two weeks

You can now interact with the map. You can click on a region to see how the objects are divided within that region. You can somewhat drag the map, and you can zoom in if you want to. There is a legend to provide some context to the circle sizes. The user has feedback of what region they are currently in with a text header.

![](https://github.com/RobinFrugte97/frontend-data/blob/master/src/images/fdHome.png)