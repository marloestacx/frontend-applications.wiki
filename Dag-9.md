Vandaag is het de laatste dag om aan het project te werken. Ik heb nog de populariteit legenda uit het vorige project erin gezet en daarna mijn wiki en readme bijgewerkt. 

```js
      // Populairity
      svg
        .append("text")
        .attr("x", 10)
        .attr("y", 330)
        .text("Popularity")
        .style("font-size", "19px")
        .attr("alignment-baseline", "middle");

      // The scale you use for bubble size
      var size = d3.scaleSqrt().domain([1, 100]).range([1, 100]);

      // Add legend: circles
      var valuesToShow = [
        { name: "Least popular", number: 10 },
        { name: "Average", number: 50 },
        { name: "Most popular", number: 100 },
      ];
      var xCircle = 110;
      var xLabel = 250;
      var yCircle = 550;

      svg
        .selectAll("legend")
        .data(valuesToShow)
        .enter()
        .append("circle")
        .attr("cx", xCircle)
        .attr("cy", function (d) {
          return yCircle - size(d.number);
        })
        .attr("r", function (d) {
          return size(d.number);
        })
        .style("fill", "none")
        .attr("stroke", "black");

      // Add legend: segments
      svg
        .selectAll("legend")
        .data(valuesToShow)
        .enter()
        .append("line")
        .attr("x1", function (d) {
          return xCircle + size(d.number);
        })
        .attr("x2", xLabel)
        .attr("y1", function (d) {
          return yCircle - size(d.number);
        })
        .attr("y2", function (d) {
          return yCircle - size(d.number);
        })
        .attr("stroke", "black")
        .style("stroke-dasharray", "2,2");

      // Add legend: labels
      svg
        .selectAll("legend")
        .data(valuesToShow)
        .enter()
        .append("text")
        .attr("x", xLabel)
        .attr("y", function (d) {
          return yCircle - size(d.number);
        })
        .text(function (d) {
          return d.name;
        })
        .style("font-size", 15)
        .attr("alignment-baseline", "middle");
```

## Samenvatting

### Wat heb ik vandaag gedaan?

Wiki en readme afgemaakt en populariteit legenda toegevoegd
