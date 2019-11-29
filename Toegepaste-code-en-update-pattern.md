### Vizhub naar local
Aan het begin ben ik met d3 aan de slag gegaan binnen Vizhub. Het fijne van Vizhub is dat je snel je d3 hebt staan en dat je vervolgens los kan gaan en gelijk resultaat ziet. Maar ik merkte al snel dat de code editor niet werkte zoals ik gewend was. Daarom ben ik gaan kijken bij andere mensen wie er wel een niet lokaal werkte en hoe de mensen die lokaal werkte dat hadden aangepakt omdat Vizhub namelijk iets magisch doet. Namelijk het bundelen van al jouw JS files, imports, etc. Eyob vertelde dat als ik lokaal wilde gaan werken, een bundler moest inzetten. Ik begon met de bundler die hij gebruikte. Eyob gebruikte rollup als bundler. Maar bij mij wilde dat niet zo lekker gaan. Ramon ging de bundler ook gebruiken en toen kwamen we erachter dat het niet het geen doet wat wij hadden gehoopt dat het deed. Ja, daar kwamen we te laat achter, maar beter laat dan nooit. Wij hadden het idee dat rollup ervoor zorgde dat we ES6 imports konden gebruiken en dat rollup dit behapbaar zou maken voor alle browsers. Dus in de essentie, het omzetten van ES6 naar ES5 en vervolgens het bundelen van alle scripts. Maar toen kwamen we erachter dat het alleen de bestanden bundelt. 

Dus ging ik een alternatief zoeken, want er moesten wel mensen zijn in de klas die dit probleem ook hadden ondervonden. Toen kwam ik bij Lennart uit die vertelde dat hij parcel gebruikte. Hij liet mij even zien dat de setup super makkelijk is en dat het precies doet wat ik nodig heb. Daarna werkte alles. Maar ik had nog geen rekening gehouden met de alle objecten die ik inlaad uit de modules van d3. Die deden namelijk vrij weinig, omdat ik mijn cdn nog in de index.html had staan.

Toen ben ik gaan kijken hoe je d3 wel modulair kunt inladen. Dat vond ik nog vrij lastig. Ik kreeg veel errors gedurende een te lange tijd dat ik ermee bezig was. Uiteindelijk was het mij bijna gelukt. Ik importeerde namelijk alle losse modules, maar om d3-tip te initialiseren (wat niet direct bij d3 hoort) heb je het d3 context nodig. En d3 zelf laadde ik niet in. Hoe ik hieromheen kon? Ik weet het niet, ik heb alles geprobeerd, maar op een goed moment was het beter om mij ervan af te zetten. Ik was dichtbij, maar het kostte mij teveel tijd.

Ik heb er wel veel van geleerd en als ik klaar ben in Leiden, wil ik nog wel graag weten waar het precies fout ging.

## D3 toegevoegde code

## Extern gebruikte code

Voorbeeld van Curran Kelleher: [https://www.youtube.com/watch?v=Qw6uAg3EO64&t=42s](https://www.youtube.com/watch?v=Qw6uAg3EO64&t=42s)

```javascript

const projection = geoFahey();
const pathGenerator = geoPath().projection(projection);
```
Laadt de map projection in en een pathgenerator.



Idee van Ramon en mij samen
```javascript
  const colorscale = d3.scaleOrdinal()
    .domain(cats)
    .range(d3.schemeCategory10);
```
Ik geef alle categorieën mee aan de domain, vervolgens geef ik schemeCategory10 mee aan de range. Ik gebruik scaleOrdinal omdat een ordinale variabele is.

Voorbeeld van Curran Kelleher: [https://www.youtube.com/watch?v=Qw6uAg3EO64&t=42s](https://www.youtube.com/watch?v=Qw6uAg3EO64&t=42s)

```javascript
  g.append('path')
    .attr('class', 'sphere')
    .attr('d', pathGenerator({
      type: 'Sphere'
    }));
```

Hier wordt de sphere in de main group gegooid.

Voorbeeld van Curran Kelleher: [https://www.youtube.com/watch?v=Qw6uAg3EO64&t=42s](https://www.youtube.com/watch?v=Qw6uAg3EO64&t=42s)

Heel erg geholpen door Lennart met de zoom factor op alle circles.

```javascript
  svg.call(zoom().scaleExtent([1, 40]).on('zoom', () => {

    g.attr('transform', event.transform);
    let zoomLevel = d3.event.transform.k;
    g.selectAll('circle').attr('r', (43 - zoomLevel) / 30);

  }));
```
Er zit een scaleExtent() op de zoom call. Die zorgt voor een limiet op de factor waarmee de gebruiker in en uit kan zoomen. De huidige hoeveelheid waarmee de gebruiker is ingezoomd sla ik op in de zoomLevel variabele. Daarna gebruik ik een formule waar Lennart mij ook bij heeft geholpen. Alleen de waardes zijn wat getweaked, er is vast een betere formule voor, maar die heb ik niet meer kunnen vinden. Overal waar ik mogelijk mijn oplossing vindt, wordt ik verblind door de overcomplexiteit van de voorbeelden. Daardoorheen kijken gaat soms goed, maar soms ook totaal niet. Maar voor nu vind ik dat het wel het gewenste resultaat geeft. 

Voorbeeld van Curran Kelleher: [https://www.youtube.com/watch?v=Qw6uAg3EO64&t=42s](https://www.youtube.com/watch?v=Qw6uAg3EO64&t=42s)

```javascript

 Promise.all([
    tsv('https://unpkg.com/world-atlas@1.1.4/world/50m.tsv'),
    json('https://unpkg.com/world-atlas@1.1.4/world/50m.json')
  ]).then(([tsvData, topoJSONdata]) => {

    
    drawMap(tsvData, topoJSONdata)

```

Hier haal ik alle landen in dankzij de tutorial van Curran. Hij wacht op twee pending promises waarna de drawMap functie wordt aangeroepen zodra de data klaar is en de promise is resolved.

Voorbeeld van Curran Kelleher: [https://www.youtube.com/watch?v=Qw6uAg3EO64&t=42s](https://www.youtube.com/watch?v=Qw6uAg3EO64&t=42s)

```javascript
function drawMap(tsvData, topoJSONdata) {
    const countryName = tsvData.reduce((accumulator, row) => {

      accumulator[row.iso_n3] = row.name;

      return accumulator;
    }, {});



    const country = feature(topoJSONdata, topoJSONdata.objects.countries);
    g.selectAll('path')
      .data(country.features)
      .enter()
      .append('path')
      .attr('class', 'country')
      .attr('d', d => pathGenerator(d))

   ....
```
Hier worden landen aangemaakt per land object uit de data.




## Eigen code

Link naar eerder gebruikte helper functies: [mijn helper functies](https://github.com/TomasS666/functional-programming/wiki/Functional-programming-in-mijn-project)


```javascript


getData(url, query).then(data => {
  console.log(data)

  initD3(data)

  return data;
})

... 

function initD3(places) {

... hier gebeurt alles ...
... misschien niet de meest elegante manier ... 

}
```

Met getData wacht ik de data af en alles wat tussendoor met de data doe. Wat ik precies met de data doe kun je hier vinden: [Link](https://github.com/TomasS666/functional-programming/wiki/Functional-programming-in-mijn-project).

Daarna call ik de functie initD3 waaraan ik de data pass.

```javascript

 const weaponGroups = d3.nest()
    .key(function (d) {
      return d.weaponFunction;
    })
    .entries(places);
```

Hier nest ik de data per categorie. Dat wil ik doen zodat ik de data kan groeperen per wapenfunctie. Als ik dan later op een legenda item klik, kan ik deze vergelijken met de categorie groepen en vervolgens die categorie groep meegeven aan update / drawcircles functie.

```javascript
// More of my own stuff
  function createSidebar() {
    const sidebarWrapper = svg.append('g')
      .attr("class", "sidebar-wrapper")
      .style('transform', `translateX(${innerWidth - 400}px`)
      .attr('height', window.innerHeight)
      .attr('width', 400);

    const sidebarWidth = sidebarWrapper.attr('width');
    const sidebarHeight = sidebarWrapper.attr('height');

    const sidebar = sidebarWrapper.append('rect')
      .attr('class', 'sidebar')
      .attr('height', sidebarHeight)
      .attr('width', sidebarWidth);

    const sidebarContent = sidebarWrapper.append('g')
      .attr('id', 'content')
      .style('transform', `translate(${30}px, ${40}px`)
      .attr('height', sidebarHeight - 20)
      .attr('width', sidebarWidth - 20);


    // I append a title, yet leave it empty till it's updated by clicking on a circle
    const title = sidebarContent.append('text')
      .attr('id', 'title')
      .text();
    

    const herkomstLand = sidebarContent.append('text')
      .attr('id', 'heritage-country')
      .text('Land van geografische herkomst:')
      .style('transform', `translateY(${(sidebarHeight / 4) * 1.5}px)`);

    const herkomstPlace = sidebarContent.append('text')
      .attr('id', 'heritage-place')
      .text('Plaats van geografische herkomst:')
      .style('transform', `translateY(${(sidebarHeight / 3) * 1.5}px)`);

    const img = sidebarContent.append('image')
      .attr('class', 'img');
  }



  function selectData(category) {

    // Wrote this myself.
    const newArray = weaponGroups.filter(item => {
      return item.key == category
    }).reduce(item => item)

    console.log(newArray)
    drawCircles(newArray.values)

    return;

  }

```
Hierboven heb ik een functie geschreven die de sidebar maakt waarin later de details van het aangeklikte object te zien zijn.

Ik maak daar al een text element aan voor de titel, het land van herkomst en de plaats van herkomst. Daarnaast maak ik een img aan die ik later update met het pad naar de afbeelding op de server.


Voor de legend heb ik inspiratie opgedaan van Laurens zijn scatterplot voorbeeld. Maar het moeilijkste gedeelte wat ik al had getackeld bij functional programming was het fixen van de colorscale 

```javascript
 function createLegend() {
    
    const legendWrapper = svg.append('g')
      .attr("class", "legend");


    legendWrapper
      .append("rect")
      .attr("x", 5)
      .attr("class", "legend-wrapper");
    // .on('click', console.log('f'));
    let clickCount = 0;
    const legendContainer = legendWrapper.append('g')
      .attr('class', 'legend-container')
      .attr('data-legend', 'container')
      .on('click', function () {

        // console.log(event.target)\

        /* Event delegation (a little ugly, yet better than multiple eventlisteners)

          Works pretty much the same way as a normal eventlistener (event), exept that the 
          event object is available already within the eventlistener.

          If the parent of all legend items it's data-legend value equals container,
          I know I'm in the right place. Itemparent is the legend item it's parent group which holds
          the text and the rect. That group contains the category and I can put an active class on it.

        */
        const upperParent = event.target.parentNode.parentNode.dataset.legend;


        if (upperParent === 'container') {
          const itemParent = event.target.parentNode;

          legendContainer.selectAll('.legend-item')
            .classed('active', false)
            .attr('class', 'legend-item');

          // if(clickCount % 2 === 0){
          //   console.log('fefefef')
          itemParent.classList.add('active');
          //   clickCount++;
          // }else{
          //   clickCount = 0;
          //   console.log('yeaa?')
          //   itemParent.classList.remove('active');  
          // }

          // Call function and give category name of the legend-item group as argument
          selectData(itemParent.dataset.category)
        }


      })

    const legend = legendContainer.selectAll(".legend")
      .data(colorscale.domain())
      .enter()
      .append("g")
      .attr("class", "legend-item")
      .attr('data-category', d => d)
      .attr("transform", function (d, i) {
        return "translate(0," + i * 35 + ")";
      })
      .on('click', function () {
        // selectData(d3.event.target.parentNode.dataset.category)
        // console.log(d)
      })

    legend.append("rect")
      .attr("x", 185 - 18)
      .attr("width", 18)
      .attr("height", 18)
      .style("fill", colorscale);

    legend.append("text")
      .attr("x", 185 - 24)
      .attr("y", 9)
      .attr("dy", ".35em")
      .attr("class", "legend-text")

      .text(function (d) {
        return capatalize(d);
      })

    legendWrapper
      .style("transform", "translate(-200px, 203px)");
    legendWrapper
      .transition().duration(2000)
      .style("transform", "translate(10px, 203px)");

  }
```


## Update pattern

Voorheen dacht ik dat "update" ook net zoals ik al had gelezen over enter() en exit() een soortgelijke ingebouwde method was die je op de data kon toepassen. Echter begreep ik het concept nog niet helemaal. Enter begreep ik wel redelijk, maar de rest nog niet. Ik ben veel video's gaan kijken omdat ik merkte dat anderen het ook nog niet helemaal begrepen. 

Op een nacht kon ik maar niet in slaap komen en bleef ik maar draaien, toen besloot ik na vele pogingen maar een video te zoeken waarin update enter en exit werd uitgelegd. De eerste paar video's begreep ik nog niet helemaal omdat het gepaard ging met overcomplexe voorbeelden. Daarna werd alles in een keer duidelijk door één video, namelijk deze:
[Video](https://www.youtube.com/watch?v=OZXYk_bgQGQ&t=1s)

Vervolgens was het mij duidelijk dat update gewoon niks anders is dan het letterlijk selecteren van de bestaande circles als die er zijn om ze vervolgens te updaten naar de passende nieuwe data. Is de selectie circles leeg, dan wordt er door data(...data).enter() gezorgd dat er voor elk object in de data iets gaat gebeuren. In mijn geval dus dat er een nieuwe cirkel wordt aangemaakt. De functie drawCircles loopt regel voor regel door de stappen heen. De eerste regels zijn niks anders dan het selecteren van de data, als die selectie leeg is, dan gebeurt er natuurlijk iets interessants bij enter, want daar voegt de functie dan voor elk object een circle toe. En als er vervolgens iets verandert, kunnen de update regels aan het begin al wel bestaande circles gebruiken om regels op toe te passen. En andersom, als er teveel circles overblijven in de dom, zorgt exit().remove() ervoor dat die circles uit de dom worden gehaald.

 ### enter() .exit() .remove()


```javascript
function drawCircles(data) {
  ...

```
```javascript

const circles = g.selectAll('circle');

    circles.data(data)
      .transition()
        .delay((d, i)=>{
          return i * 1;
        })
        .duration(700)
        .ease(d3.easeQuadOut)
        .attr("transform", function (d) {
          return "translate(" + projection([
            d.long,
            d.lat
          ]) + ")";
        })
        .style('fill', function (d) {
          return colorscale(d.weaponFunction)
        })
      .attr("r", 1);
```

```javascript

circles
      .on('mouseenter', weaponTip.show)
      .on('mouseleave', weaponTip.hide)
      .on('click', function (d) {

        // console.log(d3.select(this.parentNode))
        d3.select('.sidebar-wrapper')
          .select('text')
          .data(places)
          .text(d.title);

        d3.select('#heritage-place')
          .text(function () {
            return `Land van geografische herkomst: ${ d.plaatsnaam }`;
          });

        d3.select('#content').select('.img')
          .attr('xlink:href', d.picturePath)


        console.log(d.title);


      });

```
### .enter()
Voor elke data item waar nog geen circle voor is in de dom, zorgt enter() ervoor dat er in dit geval een circle wordt aangemaakt.
```javascript
circles.data(data).enter()
      .append("circle")
.... zelfde verhaal
```



### .exit()
Als er minder data is dan dat er circles zijn in de dom, zorgt .exit() .remove() ervoor dat de circles die overblijven worden verwijdert uit de dom.

```javascript
 circles.data(data).exit()
      .remove()
```
