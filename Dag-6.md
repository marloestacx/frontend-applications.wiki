``` js
  var color = d3.scaleOrdinal()
  .domain([data.album])
  .range([ "yellow", "pink", "grey", "red", "black", "green","blue"])
```

```js
.style("fill", function(d){ if(d.album.includes("Lover") || d.album.includes("folklore") || d.album.includes("evermore") || d.album.includes("Red") || d.album.includes("Fearless") || d.album.includes("reputation") || d.album.includes("1989") ){return color(d.album)} else {return "white"}})
```