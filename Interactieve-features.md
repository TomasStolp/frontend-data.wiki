## Zooming, circle scaling on zoom & drag
![zooming](https://github.com/TomasS666/frontend-data/blob/master/wiki/images/zoom-scale.gif)

Een kaart is een spatiale data visualisatie. Daar hoort exploratie ook bij. Je kunt hele interessante inzichten krijgen op een afstand, maar je wilt de gebruiker natuurlijk ook de mogelijkheid geven om te exploreren en meer in detail te treden. Daarom heb ik gebruik gemaakt van zoomen en dragen. Dit event zat al in het [voorbeeld van Curran Kelleher](https://www.youtube.com/watch?v=9ZB1EgaJnBU), maar daar heb ik nog een aantal dingen aan getweakt.

Ik liep er namelijk tegenaan dat er op bepaalde plekken erg veel punten waren geplot. Zoveel dat ze elkaar gingen overlappen. Dat is op het eerste gezicht geen probleem, maar op het moment dat de gebruiker gaat inzoomen op een land, behouden de cirkels in de praktijk dezelfde radius, maar dat betekent dat als je inzoomt de cirkel dat deze groter lijkt te worden. Met andere woorden, de cirkels schalen niet mee op het moment dat de gebruiker inzoomt wat erin resulteert dat de cirkels elkaar blijven overlappen. Zo kun je het onderscheid tussen verschillende objecten slecht tot niet zien. 

Daarom wilde ik hier een oplossing voor bedenken. Die oplossing was echter moeilijker te realiseren dan aanvankelijk gedacht. Ik had wel een idee in mijn hoofd, dat de circles kleiner moesten worden op het moment dat de gebruiker inzoomt. Maar toen ik ging zoeken naar soortgelijke oplossingen raakte ik al snel de weg kwijt. Dit kwam door de verschillende soorten versies van d3 en daardoor de manier waarop je zoom settings en algemeen behavior kunt toevoegen aan dat soort events.

Ik kwam er op een goed moment achter bij de documentatie van Mike Bostock dat er een functie ```javascript scaleExtent([]) ``` was. Met deze functie / method kun je een limiet toevoegen op de factor waarmee de gebruiker kan inzoomen. Vervolgens



## Tooltip
![hover](https://github.com/TomasS666/frontend-data/blob/master/wiki/images/mouseenter-tooltip.gif)

De gebruiker kan over de circles heen hoveren waardoor de titel van het object als tooltip verschijnt. Hiervoor heb ik een package gebruikt [d3-tip](https://www.npmjs.com/package/d3-tip).

## Details objecten
![object details](https://github.com/TomasS666/frontend-data/blob/master/wiki/images/on-click-update-sidebar-details.gif)

Op het moment dat de gebruiker klikt op een object op de kaart, verschijnen er details aan de rechterkant van de pagina. Ik laat de sidebar al vanaf het begin zien met daarin ook de labels zodat de gebruiker kan al kan zien dat daar mogelijk iets kan komen. Daarom moet er een mogelijkheid tot interactie zijn.

## Filteren
https://github.com/TomasS666/frontend-data/blob/master/wiki/images/click-legend-active-pointer-hover.gif

De gebruiker kan filteren op functionele wapencategorieën door op de legenda labels te klikken. De legenda item waarvan de objecten momenteel weergeven worden is gehighlight. Althans, de overige legenda items hebben een lagere opacity dan de legenda item die actief is. 

![legend-item highlight](https://github.com/TomasS666/frontend-data/blob/master/wiki/images/click-active-others-remove-class.gif)

Daardoor ziet de gebruiker duidelijk welke actief is. Vervolgens heb ik ook nog een cursor:pointer toegevoegd op alle legenda items behalve de actieve zodat de gebruiker ziet dat ze alleen op de niet geselecteerde items kunnen drukken.

### Update filteren
![update](https://github.com/TomasS666/frontend-data/blob/master/wiki/images/update-transition-legend-active.gif)

Op het moment dat de gebruiker van categorie wisselt, kun je nu duidelijk het update pattern in mijn code zien. Er zit namelijk een transition op de update. Je kunt gelijk zien dat een aantal circles verplaatsen en van kleur veranderen.
