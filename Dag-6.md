Vandag heb ik de kleuren van de cirkels toegevoegd, dit doe ik nu doormiddel van een kleuren pallet. Vervolgens kijkt hij of de album naam een van de bestaande albums is en zo niet wordt de kleur wit voor overige albums.

``` js
  var color = d3.scaleOrdinal()
  .domain([data.album])
  .range([ "yellow", "pink", "grey", "red", "black", "green","blue"])
```

```js
.style("fill", function(d){ if(d.album.includes("Lover") || d.album.includes("folklore") || d.album.includes("evermore") || d.album.includes("Red") || d.album.includes("Fearless") || d.album.includes("reputation") || d.album.includes("1989") ){return color(d.album)} else {return "white"}})
```

## Samenvatting

### Wat heb ik vandaag gedaan?

Kleuren aan de cirkels toegevoegd

### Wat ga ik morgen doen?

Legenda toevoegen