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

Vervolgens kan ik gaan beginnen aan het verwerken van alle feedback die ik heb verkregen. Met zowel die van vorige week als die van deze week heb ik nog genoeg te doen. Ik begin met een onderdeel van de feedback van vorige week, namelijk het omzetten van coördinaten naar een adres. Aangezien dit niet iets is wat ik zelf kan doen, ga ik op zoek naar een tool die dit voor mij kan doen. Ik vind verschillende converters op het internet, maar dit geeft mij niet de optie om het in mijn project te implementeren. Ik ga dus op zoek naar iets van een API die dit kan doen. Ik krijg van één van mijn medestudenten de tip om de Geocoding API van Mapbox te gebruiken. Na wat onderzoek begin ik deze API in mijn project toe te passen om vervolgens de adressen van iedere laadpaal aan de data toe te voegen. Met onderstaande functie heb ik dit gedaan.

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

## Bronnen:

* Coördinaten naar adres:
Geocoding | API. (z.d.). Mapbox. Geraadpleegd op 13 juni 2022, van https://docs.mapbox.com/api/search/geocoding/