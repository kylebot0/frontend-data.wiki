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
