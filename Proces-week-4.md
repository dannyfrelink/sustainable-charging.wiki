Deze week begin ik met een coachsessie met Koop. Hierin vertel ik ook aan hem over mijn aanpassingen sinds vorige week. Koop reageert ook vrij positief over mijn aanpassingen, aangezien merendeel ook tips van hem waren. Uiteraard had ook hij meerdere tips over wat ik nog zou kunnen aanpassen. Dit geeft me ook meerdere inzichten over wat ik in de aankomende week ga doen. Hieronder zijn de resultaten van de coachsessie op een rijtje gezet.

```
- Zero state toevoegen
    - Starten met knop
    - Tekstje met wat uitleg van de app
- Ook filters en results omlaag verplaatsen en wellicht time ding omhoog en opengeklapt houden
- Loader in de skeleton toevoegen
    - Misschien beter 1 dan doen ipv allemaal
    - Sommige plekken heb je ook maar paar resultaten
- Animatie toevoegen op het open en dichtklappen van de filters, etc.
- Meer feedback geven aan de gebruiker
    - Als er bijvoorbeeld de content veranderd door filters
    - Titeltje bij het openen van filters
```

Vervolgens kan ik gaan beginnen aan het verwerken van alle feedback die ik heb verkregen. Met zowel die van vorige week als die van deze week heb ik nog genoeg te doen. Ik begin met een onderdeel van de feedback van vorige week, namelijk het omzetten van coördinaten naar een adres. Aangezien dit niet iets is wat ik zelf kan doen, ga ik op zoek naar een tool die dit voor mij kan doen. Ik vind verschillende converters op het internet, maar dit geeft mij niet de optie om het in mijn project te implementeren. Ik ga dus op zoek naar iets van een API die dit kan doen. Ik krijg van één van mijn medestudenten de tip om de Geocoding API van Mapbox te gebruiken. (Mapbox, z.d.) Na wat onderzoek begin ik deze API in mijn project toe te passen om vervolgens de adressen van iedere laadpaal aan de data toe te voegen. Met onderstaande functie heb ik dit gedaan.

```js
const getAddressFromCoords = async (stations) => {
    return await stations.map(station => {
        return fetch(`https://api.mapbox.com/geocoding/v5/mapbox.places/${station.coordinates.longitude},${station.coordinates.latitude}.json?access_token=${process.env.API_TOKEN}`)
            .then(res => res.json())
            .then(data => {
                station['address'] = data.features;
                return station
            });
    });
}
```

Ook heb ik al sinds het project in mijn hoofd dat ik de gebruiker wil laten sorteren op duurzaamheid óf afstand. Tot nu toe heb ik alleen maar gewerkt aan het sorteren op duurzaamheid, maar nu wilde ik ook eindelijk de afstand sortering toevoegen. Helaas kan ik hiervoor niet dezelfde dataset gebruiken, doordat ik het heb gegroepeerd per energieleverancier. Hierdoor zou de sortering op afstand dan nog steeds per energieleverancier zijn. Ik besluit dus om een nieuwe dataset te maken waarbij alle laadpalen worden gesorteerd op afstand. Dit heb ik met onderstaande functie gedaan.

```js
const nearbyStationsPerDistance = [];
const connectStationsToDistance = (suppliers, stations) => {
    Object.values(stations).map(station => {
        station.map(stat => {
            suppliers.map(supplier => {
                if (stat.provider == supplier[0]) {
                    nearbyStationsPerDistance.push({
                        [stat.distance]: {
                            'value': supplier[1],
                            'stations': stat
                        }
                    });
                }
            });
        });
    });
}
```

Nu ik toegang heb tot de data die gesorteerd is op afstand, kan ik de filter werkend gaan maken. Doordat het een nieuwe variabele is geworden, ziet de layout van deze variabele er anders uit dan de vorige. Hierdoor kan ik niet letterlijk dezelfde functie opnieuw gebruiken voor het invullen van de data. Ik besluit dus het deel wat ik wél vanuit de vorige functie kan hergebruiken, in een aparte functie te zetten. Vervolgens schrijf ik het wisselende deel in een functie en roep ik de aparte functie hierin aan. Met wat `eventListeners` op de sorteer- en filterknoppen maak ik de cirkel rond en zorg ik dat alles vlekkeloos werkt.

```js
socket.on('fill-in-data', (stationsBySupplier, stationsByDistance) => {
    chargingStations.classList.remove('hidden');
    loaderSection.classList.add('hidden');

    sortBy.addEventListener('change', () => {
        if (sortBy.value == 'sustainability') {
            fillInChargingStationsBySupplier(stationsBySupplier);
        } else if (sortBy.value == 'distance') {
            fillInChargingStationsByDistance(stationsByDistance, stationsBySupplier);
        }
    });

    radiusFilter.addEventListener('change', () => {
        if (sortBy.value == 'sustainability') {
            fillInChargingStationsBySupplier(stationsBySupplier);
        } else if (sortBy.value == 'distance') {
            fillInChargingStationsByDistance(stationsByDistance, stationsBySupplier);
        }
        results.textContent = `${resultsAmount} results`;
    });

    fillInChargingStationsBySupplier(stationsBySupplier);
    results.textContent = `${resultsAmount} results`;

    radiusFilter.addEventListener('change', () => {
        fillInChargingStationsBySupplier(stationsBySupplier);
        results.textContent = `${resultsAmount} results`;
    });
});

const fillInChargingStationsByDistance = (stations, value) => {
    resultsAmount = 0;
    const baseValue = Object.values(value[0])[0].value;

    stations.map(station => {
        Object.values(station).map(stat => {
            let sustainabilityScore = document.createElement('p');
            let sustainabilityValue = stat.value;
            sustainabilityScore.textContent = `Sustainability score: ${Math.round(baseValue / sustainabilityValue * 100)}%`;

            insertContent(stat.stations, sustainabilityScore);
        });
    });
}

const fillInChargingStationsBySupplier = stations => {
    resultsAmount = 0;
    const baseValue = Object.values(stations[0])[0].value;

    return stations.map(station => {
        return Object.keys(station).map(operator => {
            return station[operator].stations.map(stat => {
                let sustainabilityScore = document.createElement('p');
                let sustainabilityValue = station[operator].value;
                sustainabilityScore.textContent = `Sustainability score: ${Math.round(baseValue / sustainabilityValue * 100)}%`;

                insertContent(stat, sustainabilityScore);
            });
        });
    });
}
```

Ik ga verder met het toevoegen van de data voor het bekijken van de beste tijden voor het opladen van je auto. Hiervoor heb ik eerder al de data opgehaald, maar moet ik nu de data gaan opschonen en berekeningen maken waarmee ik kan bepalen wat de beste tijden zijn. Dit doe ik door eerst alle data voor goede elektriciteit en slechte elektriciteit op te splitsen. Vervolgens tel ik de resultaten van iedere categorie bij elkaar op, zodat ik per categorie weet wat het totaal aantal stroom is. Hierdoor kan ik het aandeel van goede elektriciteit berekenen door de goede elektriciteit te delen door de totale hoeveelheid elektriciteit. Deze waardes geef ik daarna aan een variabele mee met hierbij het tijdstip waar het bij hoort.

```js
let data = [];
    Object.keys(timesData).map(time => {
        let badMaterial = {};
        let goodMaterial = {};
        timesData[time].map(results => {
            if (results._field == 'gas' || results._field == 'coal') {
                badMaterial[results._value] = results;
            } else {
                goodMaterial[results._value] = results;
            }
        });
        let badMaterialTotal = Object.keys(badMaterial).map(Number).reduce((partialSum, a) => partialSum + a, 0);
        let goodMaterialTotal = Object.keys(goodMaterial).map(Number).reduce((partialSum, a) => partialSum + a, 0);
        let badMaterialResults = [];
        Object.values(badMaterial).map(results => {
            badMaterialResults.push(results);
        });
        let goodMaterialResults = [];
        Object.values(goodMaterial).map(results => {
            goodMaterialResults.push(results);
        });

        let badMaterialObject = { [badMaterialTotal]: badMaterialResults[0]._time };
        let goodMaterialObject = { [goodMaterialTotal]: goodMaterialResults[0]._time };

        let badValue = Number(Object.keys(badMaterialObject)[0]);
        let goodValue = Number(Object.keys(goodMaterialObject)[0]);
        let totalValue = badValue + goodValue;
        let calculate = `${Math.round(goodValue / totalValue * 100)}%`;

        data.push({ [calculate]: Object.values(badMaterialObject)[0] })
    });
```

Nu ik alle waardes in een variabele heb verzameld, kan ik verder met het bekijken welke tijdstippen het beste scoren. Dit doe ik door te gaan filteren door de array die ik heb gemaakt. In deze filter kijk ik naar iedere score in de array. Als deze score hoger is dan 50% goede elektriciteit, dan behoud ik de waarde. Als dit niet het geval is, verwijder ik deze uit de array. Via de volgende regel code doe ik dat:
`const bestTimes = data.filter(d => Number(Object.keys(d)[0].split('%')[0]) > 50);`

Nu ik de beste tijden heb verzameld, kan ik verder gaan met het weergeven van deze data in mijn browser. Aangezien ik gebruik maak van EJS, geef ik de variabele, waar de beste tijden in staan, mee in de `res.render`. Hierdoor kan ik in mijn EJS bestand door Javascript te schrijven de data in HTML vorm invullen. Voor nu doe ik dit gewoon even door per tijdstip een `article` aan te maken. In deze article voeg ik een paragraaf toe met hierin het tijdstip en de waarde van de score.

```ejs
<% bestTimes.forEach(function(time) { %>
    <article>
        <p>
            <%= Object.keys(time)[0] %>: <%= Object.values(time)[0] %>
        </p>
    </article>
<% }) %>
```

### Reviewsessies

Vervolgens is het weer tijd voor de eerste review van deze week. Het begint deze week met een code review en ik heb mij hiervoor ingeschreven bij Justus Sturkenboom. Aan het begin van de code review vraagt hij aan mij waar ik graag hulp bij zou willen ontvangen. Ik kon helaas deze dag mijn laptop niet meenemen, dus kom weinig laten zien, behalve hetgeen wat op mijn GitHub stond. Ook de live versie van mijn project had helaas toevallig op hetzelfde moment een storing. Ik besloot dus feedback te vragen op mijn gebruik van `Sockets.io`, aangezien dit het vak is wat Justus in het vorige blok in les gaf. Hieronder zijn de tips te vinden die hij mij hierover en over nog wat andere dingen gaf.

```
- Sockets heeft een eigen fallback in het systeem
    - Is dus niet nodig om zelf een fallback hiervoor te maken
- Sockets rooms is goed om te gebruiken voor mijn website
    - Je hoeft geen random getal te geven aan iedere room
        - Socket doet dit al automatisch
        - Room joinen met socket.id (unieke value)
    - Vergeet bij disconnect niet ook de rooms te verwijderen
        - Misschien met een cooldown timer voor als de gebruiker nog terugkeert
            - Kan de gebruiker terug naar dezelfde room
- Vind je selects een fijne optie?
    - Wellicht een slider voor radius filter
        - Misschien een bolletje die je groter en kleiner kan slepen
```

## Bronnen:

* Coördinaten naar adres:
Geocoding | API. (z.d.). Mapbox. Geraadpleegd op 13 juni 2022, van https://docs.mapbox.com/api/search/geocoding/

* Slider voor radius:
https://nikitahl.com/style-range-input-css