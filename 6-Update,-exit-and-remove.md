# Update, exit and remove
To be able to filter the collection on category i need to make an update, exit and remove pattern. This pattern needs to be able to filter the categories and adjust the size to them. The legend i made should also be able to update as the maximum size always changes.

## Update
This is the full on update function, this gets called whenever i adjust the input.
```javascript
export function update(data, projection) {
   const svg = select('.datavisualisation');
  const minValue = d3.min(data, function(d) {
    return d.values.length;
  });
  const maxValue = d3.max(data, function(d) {
    return d.values.length;
  });
  const size = d3
    .scaleSqrt()
    .domain([0, maxValue])
    .range([0, 25]);
  console.log(data)
 
  const color = d3
    .scaleLinear()
    .domain([0, maxValue])
    .range(['#5BECFE', '#0481ff', '#005ab4']);
  const circle = svg.selectAll('circle');
  circle
    .transition()
    .duration(500)
    .attr('r', 0);

  circle
    .data(data)
    .exit()
    // .remove();
  
  setTimeout( () => {
  circle
    .attr('cx', d => projection([d.long, d.lat])[0])
    .attr('cy', d => projection([d.long, d.lat])[1]);

  circle
    .data(data)
    .transition()
    .duration(500)
    .attr('r', d => size(d.values.length))
    .style('fill', d => color(d.values.length));
    }, 500);
  
	hover(circle, data, size)
 	addLegend(data, size, maxValue, minValue);
}
```

### Declare variables
To make the update happen i need to declare some variables in this function. Things like svg, circle etc. are not that important, those are declared for better readability. The min and max value are declared so i can adjust the legend. That function gets called all the way at the bottom. The size and color had to be in this separated in this function so i dont get old values from the original plotted values. 
```javascript
 const svg = select('.datavisualisation');
  const minValue = d3.min(data, function(d) {
    return d.values.length;
  });
  const maxValue = d3.max(data, function(d) {
    return d.values.length;
  });
  const size = d3
    .scaleSqrt()
    .domain([0, maxValue])
    .range([0, 25]);
  console.log(data)
 
  const color = d3
    .scaleLinear()
    .domain([0, maxValue])
    .range(['#5BECFE', '#0481ff', '#005ab4']);
  const circle = svg.selectAll('circle');
```
### Update
Next i needed to adjust the values according to the new data that's being passed in. First i set the radius of each circle to 0, this is just for animation purposes. Next i remove the circles i dont have in my data anymore with the exit method. Then i set a timeout, just so the animation can transition smoothly. I then update the data with the new longitude and latitude and i set the radius to the new values of my data. 
```javascript
circle
    .transition()
    .duration(500)
    .attr('r', 0);

circle
    .data(data)
    .exit()
    // .remove();
  
  setTimeout( () => {
  circle
    .attr('cx', d => projection([d.long, d.lat])[0])
    .attr('cy', d => projection([d.long, d.lat])[1]);

  circle
    .data(data)
    .transition()
    .duration(500)
    .attr('r', d => size(d.values.length))
    .style('fill', d => color(d.values.length));
    }, 500);
```
