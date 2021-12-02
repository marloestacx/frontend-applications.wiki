Vandaag heb ik de legenda in mijn project gezet, ik wilde het iets anders doen dan bij het vorige project door nu door de data heen te loopen. 

```js
      let albums = [];
      data.forEach((data) => {
        if (albums.includes(data.album)) {
        } else {
          albums.push(data.album);
        }
      });

      svg
        .append("text")
        .attr("x", 10)
        .attr("y", 40)
        .text("Album")
        .style("font-size", "19px")
        .attr("alignment-baseline", "middle");

      let yas = 70;
      colors.forEach((colors) => {
        svg
          .append("circle")
          .attr("cx", 10)
          .attr("cy", yas)
          .attr("r", 6)
          .style("fill", colors.color);
        svg
          .append("text")
          .attr("x", 30)
          .attr("y", yas)
          .text(colors.album)
          .style("font-size", "15px")
          .attr("alignment-baseline", "middle");
        yas = yas + 30;
      });
      svg
        .append("circle")
        .attr("cx", 10)
        .attr("cy", 280)
        .attr("r", 6)
        .style("fill", "white")
        .style("stroke", "black");
      svg
        .append("text")
        .attr("x", 30)
        .attr("y", 280)
        .text("Other")
        .style("font-size", "15px")
        .attr("alignment-baseline", "middle");
```

Daarna hebben Roel en ik elkaar feedback gegeven. Een deel hiervan heb ik meteen aangepast zoals het verwijderen van ongebruikte code.

## Samenvatting

### Wat heb ik vandaag gedaan?

Legenda toegevoegd en peerfeedback gegeven

### Wat ga ik morgen doen?

De hover toevoegen