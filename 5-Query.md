# Query and data

This is the original query that i use to get the first page of the data. Because i wanted to visualize the whole dataset, i needed way more than 10000 objects. So i had to do multiple fetches to get the data. The data that i get however contains the country, the latitude, longitude, and the medium that was used for the object. To get a more broad idea of what medium was used, i had to query that one a couple of times. 

```sparql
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
  		
  } LIMIT 10000
```

Because i wanted to get more data and more objects i had to use somekind of offset. I do that with a fetch that calls a function that gets the data multiple times. I send an offset of 10000 to the function and it increases each time. That way i can get all the data of the collection.

```sparql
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
```

## The data
The data i receive is in it's raw form not easy to work with so i have to transform it. Since it's just the amount of objects, and the longitude and the latitude were put in correctly, i don't have to clean the data. 
```json
{
        "cho": {
          "type": "uri",
          "value": "https://hdl.handle.net/20.500.11840/1033475"
        },
        "lat": {
          "type": "literal",
          "value": "-18.8"
        },
        "long": {
          "type": "literal",
          "value": "169.08333"
        },
        "placeName": {
          "type": "literal",
          "value": "Vanuatu"
        },
        "materialLabel": {
          "type": "literal",
          "value": "procedés en technieken"
        }
  }
```

### Transforming data
To transform the data to the right format that D3 accepts i have to nest it. But before i do that i also want to get all the objects in the database. The full code for the data is shown below.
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

### Transforming
Before i can transform my data i have to wait for all the data to load. Once it has all loaded i flatten the array using the array.prototype.flat() function. Because i know i just want to flatten it 1 layer i put a 1 in the flat function. Next i use d3.nest() to give each country a key with it's name and count how many times an object has the same country. To each value i give a longitude, latitude, landName and materialName.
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
  return newArray;
}
```

### Transformed data
Once the data has been transformed it should look like this (It's straight from the console). The values array is the array with how many objects that are in that country.
```
0: {key: "Iran", values: Array(1875), place: "Iran", long: "51.42151", lat: "35.69439", …}
1: {key: "Saudi Arabia", values: Array(2068), place: "Saudi Arabia", long: "41.20422", lat: "21.62425", …}
2: {key: "Turkey", values: Array(3195), place: "Turkey", long: "37.00195", lat: "39.79165", …}
3: {key: "Libya", values: Array(463), place: "Libya", long: "20.22625", lat: "30.75545", …}
4: {key: "Indonesia", values: Array(790406), place: "Indonesia", long: "127.90833", lat: "-0.3955", …}
5: {key: "Angola", values: Array(3138), place: "Angola", long: "12.21667", lat: "-5.43333", …}
6: {key: "Israel", values: Array(139), place: "Israel", long: "35.1093", lat: "31.80592", …}
7: {key: "Australia", values: Array(997), place: "Australia", long: "122.541", lat: "-16.92972", …}
8: {key: "Brazil", values: Array(4141), place: "Brazil", long: "-57.81667", lat: "-20.91667", …}
9: {key: "Chile", values: Array(307), place: "Chile", long: "-71.62963", lat: "-33.036", …}
10: {key: "Malaysia", values: Array(1291), place
```