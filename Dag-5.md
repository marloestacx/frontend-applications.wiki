Vandaag heb ik een hover aan de cirkels toegevoegd, dit werkte iets anders dan in het vorige project. De code die ik in het vorige project had gebruikt werkte hier niet waardoor ik heb gezocht naar een andere manier om de album titel te laten zien.

```js

      // Hover show song titel
      .on("mouseover", function(d, data) {	
        d3.select(this).transition()
          .duration('50')
          .attr('opacity', '.85');
        div.transition()		
            .duration(200)		
            .style("opacity", .9);
            
          d3.select('#toolTip')
        // take position of mouse for position of tooltip
        .style('left', d.pageX + 'px')
        .style('top', d.pageY + 'px')
        d3.select('#type').text(data.name);
        })	
        //Change opacity bubble when mouse is on				
      .on("mouseout", function(d) {	
        d3.select(this).transition()
          .duration('50')
          .attr('opacity', '1');
            
          div.transition()		
              .duration(500)		
              .style("opacity", 0);	
    });
```
## Samenvatting

### Wat heb ik vandaag gedaan?

Hover toegevoegd

### Wat ga ik volgende week doen?

Kleuren pallet toevoegen
