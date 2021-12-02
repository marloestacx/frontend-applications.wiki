Vandaag heb ik de filter functie die ik ook in het vorige project had toegevoegd aan dit project. In mijn oude project gebruikte ik update en exit.remove alleen dit werkte niet in mijn nieuwe project. Hierdoor verwijder ik nu standaard de oude svg voordat er een nieuwe wordt aangemaakt. 

```js
//remove old svg
svg.selectAll("*").remove();
```
```js
 //filter
    d3.select("#filter").on("change", function () {
      // This will be triggered when the user selects or unselects the checkbox
      const checked = d3.select(this).property("checked");
      if (checked === true) {
        // Checkbox was just checked
        // Keep only data with artist Taylor Swift
        const filtered_data = data.filter((d) => d.artist === "Taylor Swift");
        // Update the chart with the filtered data
        circlePack(filtered_data);
      } else {
        // Checkbox was just unchecked
        // Update the chart with all the data we have
        circlePack(data);
      }
    });
```

Hierna heb ik nog routing toegevoegd zodat je de barchart op een nieuwe pagina kunt zien. 
```js
export default function App() {
  return (
    <div className="App">
      <div className="nav">
        <Link to="/">BubbleChartPage</Link>
        <Link to="/BarChartPage">BarChartPage</Link>
      </div>
      <Routes>
        <Route path="/" element={<BubbleChartPage />} />
        <Route path="/BarChartPage" element={<BarChartPage />} />
      </Routes>
    </div>
  );
}
```

## Samenvatting

### Wat heb ik vandaag gedaan?

Filter en routing toegevoegd

### Wat ga ik morgen doen?

Readme en wiki afmaken