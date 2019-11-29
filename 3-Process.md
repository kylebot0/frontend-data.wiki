## Intro
In this course we had to create an interactive visualization using D3, but what is D3?

> D3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation.

For more information on D3, visit [4 D3](https://github.com/kylebot0/frontend-data/wiki/4-D3)

## Concept 
To view the concept and it's different versions [check here](https://github.com/kylebot0/frontend-data/wiki/2-Concept)

## Data cleaning
After we chose what kinda data we were gonna use, i saw that i didn't need a lot of data cleaning. So i had to do an exercise that cleaned some of the data up. More on that you can find on another repo: [4 Exercises](https://github.com/kylebot0/functional-programming/wiki/4-Exercises). 

## Visualisation
First before i wanted to make a map i had to get the data. So i wanted to fix my query and get it loaded in. I did that with the functions below. For even more info on the data and the query visit [5 Query and data](https://github.com/kylebot0/frontend-data/wiki/5-Query)
```javascript
let offset = 0;
let array = [];
export async function getData(url, query){
	let data = await loadData(url, query)
  const fullArray = data.flat(1);
   let newArray =  d3.nest()
  .key(d => { return d.landLabel.value})
  .entries(fullArray);
   newArray.forEach(item => {
    item.place = item.values[0].landLabel.value;
    item.long = item.values[0].long.value;
    item.lat = item.values[0].lat.value;
     item.material = item.values[0].materialLabel.value;
  })
  console.log(newArray)
  return newArray;
}

async function loadData(url, query){
  for(let i = 0;i <100; i++){
    await runQuery(url, query)
    console.log(array)
  }
  return array;
}

async function runQuery(url, query){
  offset += 10000;
  const queryOffset = `

  PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
  PREFIX geo: <http://www.opengis.net/ont/geosparql#>
  PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
  PREFIX gn: <http://www.geonames.org/ontology#>
  PREFIX dct: <http://purl.org/dc/terms/>

  SELECT 	?lat ?long ?landLabel ?materialLabel WHERE {
          ?cho dct:spatial ?place .
          ?place skos:exactMatch/wgs84:lat ?lat .
          ?place skos:exactMatch/wgs84:long ?long .
          ?place skos:exactMatch/gn:parentCountry ?land .
          ?land gn:name ?landLabel .
        ?cho dct:medium ?medium .
       ?medium skos:broader ?medium2 .
			?medium2 skos:broader ?medium3 .
  		?medium3 skos:broader ?medium4 .
  		?medium4 skos:broader ?mediumBroad .
  		?mediumBroad skos:prefLabel ?materialLabel .

    } LIMIT 10000 OFFSET ${offset}
  `
   await d3.json(url +"?query="+ encodeURIComponent(queryOffset) + "&format=json")
    .then(data => data.results.bindings)
  	.then(json => {
    array.push(json)
  })
}
```
### Nest
To transform the data to the right format that D3 accepts i have to nest it. But before i do that i also want to get all the objects in the database. With the nest i search for each unique country and make it into 1 country with values from the objects within.  I use d3.nest() for that, i need to give it a key(which is the name of the country) and i loop over the array to get values from the children nodes.
```javascript
export async function getData(url, query){
	let data = await loadData(url, query)
  const fullArray = data.flat(1);
   let newArray =  d3.nest()
  .key(d => { return d.landLabel.value})
  .entries(fullArray);
   newArray.forEach(item => {
    item.place = item.values[0].landLabel.value;
    item.long = item.values[0].long.value;
    item.lat = item.values[0].lat.value;
     item.material = item.values[0].materialLabel.value;
  })
  console.log(newArray)
  return newArray;
}
```

### Multiple fetches
To get the objects i need to run a query multiple times, but i have to add an offset to the query, so it skips to the next page. I do that with this function. Everytime i run a fetch i do have to wait for it, otherwise i might end up ddossing my endpoint, and i don't want that. I can take a while to run all of this, but once it has already run, it will go faster. I put these fetches in an empty array, so it will end up with an array of 100 objects and each object has an array of 10000 objects, so i still need to transform that. 
```javascript
async function loadData(url, query){
  for(let i = 0;i <100; i++){
    await runQuery(url, query)
    console.log(array)
  }
  return array;
}

async function runQuery(url, query){
  offset += 10000;
  const queryOffset = `
    #{enter full query here}
    } LIMIT 10000 OFFSET ${offset}
  `
   await d3.json(url +"?query="+ encodeURIComponent(queryOffset) + "&format=json")
    .then(data => data.results.bindings)
  	.then(json => {
    array.push(json)
  })
}
```

## Making the map
Making the map was actually much simpler than i first thought it would be. I needed a technique named GeoJson, which contained the data for a world map. Then i needed to read that file and append paths to it. I do that with 
```
.data().enter().append('path')
```
D3 automatically uses the projection to make it actually look like a map, that's why i make the variable pathGenerator. It's built in D3 itself. Once again i couldn't have done this without my teachers example and with the work of my group, which made it much simpler.
```javascript
export function getMap(svg, projection) {
  const pathGenerator = geoPath().projection(projection);
  setup(svg, pathGenerator);
  d3.json('https://enjalot.github.io/wwsd/data/world/world-110m.geojson').then(data => {
    svg
    	.append('g')
      .selectAll('path')
      .data(data.features)
      .enter()
      .append('path')
      .attr('class', 'country')
      .attr('d', pathGenerator);
  });
}

function setup(svg, pathGenerator) {
  svg
    .append('path')
    .attr('class', 'sphere')
    .attr('d', pathGenerator({ type: 'Sphere' }));
}

```

## Plotting the cords
Because i already declared the projection i could just use it to plot a latitude and longitude on the map. Let's ignore the maxValue and minValue for a bit and look closer at some other code.
```javascript
function plotLatLong(data) {
  console.log(data);
  const maxValue = d3.max(data, function(d) {
    return d.values.length;
  });
  const minValue = d3.min(data, function(d) {
    return d.values.length;
  });
  const color = d3
    .scaleLinear()
    .domain([0, maxValue])
    .range(['#5BECFE', '#0481ff', '#005ab4']);
  const size = d3
    .scaleSqrt()
    .domain([0, maxValue])
    .range([1, 25]);
  svg
    .selectAll('.sphere')
    .data(data)
    .enter()
    .append('circle')
    .attr('cx', d => projection([d.long, d.lat])[0])
    .attr('cy', d => projection([d.long, d.lat])[1])
    .attr('r', d => size(d.values.length))
    .style('fill', d => color(d.values.length));

  hover(svg.selectAll('circle'), data, size);
  addLegend(data, size, maxValue, minValue);
}
```

Because i got the data from earlier in my application i could just pass it in as a parameter. First i select the map itself (not the countries). Then i enter in the data and append a circle for each parent node. As an attribute a circle can get multiple things:
1. Cx value, which are the cords on the x axis
2. Cy value, which are the cords on the y axis
3. And a r value, which is the radius of the circle.

I then use the projection to plot the lat and long. The size i determine with how many values a country has. The more values it has, the bigger it gets. The same happens with color.
```javascript
svg
    .selectAll('.sphere')
    .data(data)
    .enter()
    .append('circle')
    .attr('cx', d => projection([d.long, d.lat])[0])
    .attr('cy', d => projection([d.long, d.lat])[1])
    .attr('r', d => size(d.values.length))
    .style('fill', d => color(d.values.length));
```