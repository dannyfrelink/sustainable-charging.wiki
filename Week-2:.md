Deze week hebben wij twee meetings ingepland met de opdrachtgever. De eerste vind plaats op de maandag en de tweede op de vrijdag. Dit heeft te maken met het Hemelvaart weekend van vorige week. De maandag begint dus met wat kleine aanpassingen en voorbereidingen op de meeting. Vervolgens gaan wij in de loop van de dag op weg naar de opdrachtgever voor de meeting. Tijdens de meeting bespreken we eerst kort onze [debriefing](https://github.com/dannyfrelink/hoe-fossielvrij-is-deze-laadpaal/wiki/Debriefing) die wij vorige week hebben gemaakt. Vervolgens bespreken we onze voortgang van de afgelopen week. Ik besluit dat ik vooral mijn concept aan ze ga voorleggen. Hier kreeg ik vervolgens feedback op en hulp bij hoe ik dingen het beste kan aanpakken. Hieronder is mijn feedback terug te vinden, samen met een aantal punten die ik uit de feedback van anderen heb getrokken.

```
- Turf.js voor geografische berekeningen
- Hoe kan je de gebruiker verleiden om later of ergens anders op te laden
    - Speelse manier in de pop-ups
- Ze maken vooral de conclusies wanneer je in de aankomende 48 uur het beste kan laden (minste CO2 uitstoot per kWh)
    - Krijgen nog een schaal van welke waardes ‘goed’ zijn en welke niet
- Radius van 200-500 meter voor laadpalen ophalen
    - Mensen gaan niet heel ver omrijden voor auto opladen
```

De tweede dag heb ik meer tijd om verder te werken aan mijn project. Aangezien er meerdere datasets zijn waar ik gebruik van wil maken, is het zaak om deze te combineren. Zo heeft één dataset een overzicht van alle energieleveranciers met een duurzaamheid score en een ander alle laadpalen. Ik wil ervoor zorgen dat de energieleveranciers worden gesorteerd op scores van goede duurzaamheid naar slechte duurzaamheid. Vervolgens wil ik de laadpalen die onderdeel zijn van deze leveranciers dan daaraan koppelen. Zo kan ik ervoor zorgen dat iedere laadpaal een bepaalde score bevat. Eerst besluit ik om de energieleveranciers te sorteren o.b.v. de score die zij krijgen (zie code hieronder). Ook filter ik de onnodige informatie over de energieleverancier eruit. Wanneer ik de laadpalen vervolgens hieraan wil koppelen, kom ik erachter dat de energieleverancier en de operator van de laadpaal niet over dezelfde naam beschikken. Het koppelen zal ik dus moeten uitstellen tot een later moment.

```js
const energySupplierEmission = await getData();
const sortedEnergySuppliers = Object.entries(energySupplierEmission)
    .sort(([, a], [, b]) => a._value - b._value)
    .map(supplier => [supplier[0], supplier[1]._value]);

async function getData() {
    const query = `from(bucket: "providers")
    |> range(start: -28h, stop: -27h)
    |> filter(fn: (r) => r["_measurement"] == "past_providers")`;

    try {
        const rows = await queryApi.collectRows(query);
        const data = groupBy(rows, "_field");
        return data;
    } catch (error) {
        console.error(error);
        return [];
    }
}
```

Mijn dag vervolgde ik met het berekenen van een afstand tussen twee punten. Dit moet gedaan worden met invoer van 2 latitude en 2 longitude waardes. Ik moet zeggen dat ik zelfstandig geen idee heb over hoe ik dit zou moeten doen. Ik besluit daarom het één en ander te gaan googelen. Veel van de resultaten leggen uit hoe de wiskundige berekening werkt, maar dit klinkt allemaal erg lastig voor mij. Vandaar dat ik mijn zoektocht vervolg naar een eventuele API. Echter blijkt dat je voor deze API's allemaal geld moet betalen en daar heb ik geen behoefte aan. Uiteindelijk vind ik eindelijk een bron die de afstand berekent tussen twee coördinaten. (GeeksforGeeks, 2021) Hieronder is te zien hoe deze berekening tot stand komt.

```js
const distance = (lat1, lat2, lon1, lon2) => {
    // The math module contains a function named to Radians which converts from degrees to radians.
    lon1 = lon1 * Math.PI / 180;
    lon2 = lon2 * Math.PI / 180;
    lat1 = lat1 * Math.PI / 180;
    lat2 = lat2 * Math.PI / 180;

    // Haversine formula
    let dlon = lon2 - lon1;
    let dlat = lat2 - lat1;
    let a = Math.pow(Math.sin(dlat / 2), 2)
        + Math.cos(lat1) * Math.cos(lat2)
        * Math.pow(Math.sin(dlon / 2), 2);

    let c = 2 * Math.asin(Math.sqrt(a));

    // Radius of earth in meters. Use 3956 for miles
    let r = 6371000;

    // calculate the result
    return (Math.round(c * r));
}
```

Het probleem bij bovenstaande functie is dat ik als resultaat een lijst met allemaal `Promises` terug krijg. Deze promises zijn allemaal `<pending>`, wat dus betekent dat ze nog niet uitgevoerd zijn. Ik ga dus op zoek naar een manier hoe ik ervoor kan zorgen dat deze eerst uitgevoerd worden, voordat ik verder ga naar het volgende. Zelf kon ik hier weinig over vinden, maar met wat hulp van Joost kwam ik bij `Promise.all`. Dit zorgt ervoor dat de Promises die je hieraan meegeeft eerst worden uitgevoerd. Met een `.then` kan je vervolgens met de uitgevoerde data weer verder werken. Ik kreeg dit eerst niet helemaal aan de praat en bleef ik over met een array van `Promise objecten`. Echter bleek dat ik mijn `Promise.all` niet op het juiste onderdeel had gezet, waardoor deze niet goed werd uitgevoerd. Zie hieronder hoe ik uiteindelijk mijn data uit de Promises heb gehaald en meegegeven aan een nieuwe variabele.

```js
let sortedStations;
await Promise.all(distancedStations).then(async (stations) => {
    sortedStations = await groupBy(stations, 'operatorName');
});
```

Nu ik dit probleem na lang proberen eindelijk had opgelost, kon ik verder gaan met het volgende. Ik had al aangegeven dat ik er eerder achter was gekomen dat de operators van de laadpalen niet hetzelfde zijn als de energieleveranciers. Ook is hier geen database van waar wij toegang tot hebben gekregen. Ik besluit dus alle operators op te zoeken om te kijken waar zij bijhoren. Wanneer ik hier niks over kon vinden, besloot ik om hen toe te wijzen aan een random leverancier. Hierdoor kon ik in ieder geval voor nu ongestoord verder met mijn project. Ik schrijf hiervoor een functie waarmee ik check waaraan de operator gelijk is en zet vervolgens handmatig het resultaat naar een energieleverancier naar keuze. Hieronder is deze functie terug te vinden.

```
const renameOperatorStations = stations => {
    return stations.map(station => {
        let operatorName = station.operatorName;
        if (operatorName == 'PitPoint') {
            station.operatorName = 'TotalGasPower';
        } else if (operatorName == 'EV-Box') {
            station.operatorName = 'Engie';
        } else if (operatorName == 'LastMileSolutions') {
            station.operatorName = 'Engie';
        } else if (operatorName == 'Allego') {
            station.operatorName = 'Vattenfall';
        } else if (operatorName == 'Community by Shell Recharge') {
            station.operatorName = 'EnergieDirect';
        } else if (operatorName == 'Alfen') {
            station.operatorName = 'Vandebron';
        } else if (operatorName == 'E-Flux') {
            station.operatorName = 'BudgetEnergie';
        }
        return station;
    });
}
```

Aangezien alle laadpalen nu een `operatorName` hebben die gelijk is aan de naam van een energieleverancier, is het tijd om deze met elkaar te gaan koppelen. Hiervoor schrijf ik wederom een nieuwe functie (zie hieronder). In deze functie kijk ik welke energieleveranciers er allemaal over een laadpaal beschikken die op dit moment bij jou in de buurt beschikbaar is. Wanneer dit het geval is, maak ik voor deze energieleveranciers een nieuw object aan met hierin de naam van de leverancier, hun duurzaamheid score én alle laadpalen die bij hun horen. Aangezien er ook meerdere energieleveranciers zijn waar geen laadpalen bij horen, filter ik deze met een simpele regel code er gemakkelijk uit.

```js
const connectStationsToSupplier = (suppliers, stations) => {
    return suppliers.map(supplier => {
        if (stations[supplier[0]]) {
            return {
                [supplier[0]]: {
                    'value': supplier[1],
                    'stations': stations[supplier[0]]
                }
            }
        }
    }).filter(e => e)
}
```

Met alle data die aan elkaar gecombineerd is, is het mogelijk om deze weer te gaan geven zoals ik dit wil. Ik besluit eerst het één en ander te gaan doen aan het design. Het is namelijk wel zo handig om eerst te weten wat je wilt tonen en hoe je dit wilt doen, voordat je je data gaat inladen. Ik besluit voor nu gebruik te maken van dummy data, zodat ik dit gemakkelijk kan vormgeven met CSS. Zo kan ik ook makkelijk zien hoe alles eruit ziet en of alles past zoals het moet doen. Vervolgens ging ik de data die ik had verzameld allemaal invullen in plaats van de dummy data. Op deze manier was ik vrij snel klaar met het invullen van mijn data in de code.

### invullen van de data in code

```js
stations.map(station => {
    Object.keys(station).map(operator => {
        station[operator].stations.map(stat => {
            let latitude = stat.coordinates.latitude;
            let longitude = stat.coordinates.longitude;

            // Create each charging station
            let chargingStation = document.createElement('a');
            chargingStation.setAttribute('href', `http://www.google.com/maps/place/${latitude},${longitude}`);
            chargingStation.setAttribute('target', '_blank');

            // Create content of each charging station
            let distanceText = document.createElement('h2');
            distanceText.textContent = `${stat.distance} meters`;
            let operatorText = document.createElement('p');
            operatorText.textContent = stat.operatorName;
            let sustainabilityScore = document.createElement('p');
            sustainabilityScore.textContent = 'Sustainability score: ';
            let sustainabilityValue = station[operator].value;
            if (sustainabilityValue <= 150) {
                sustainabilityScore.classList.add('good_sustainability')
            } else if (sustainabilityValue > 150 && sustainabilityValue <= 250) {
                sustainabilityScore.classList.add('decent_sustainability')
            } else if (sustainabilityValue > 250 && sustainabilityValue <= 350) {
                sustainabilityScore.classList.add('bad_sustainability')
            } else if (sustainabilityValue > 350) {
                sustainabilityScore.classList.add('terrible_sustainability')
            }
            let button = document.createElement('button');

            // Append children
            chargingStation.append(distanceText, operatorText, sustainabilityScore, button);
            chargingStations.appendChild(chargingStation);
        })

    })
});
```

### Design dummy en echte data

Design dummy data          |  Design echte data
:-------------------------:|:-------------------------:
![Design dummy data](https://github.com/dannyfrelink/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/design.png) | ![Design echte data](https://github.com/dannyfrelink/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/filled-in-data.png)

### Socket Rooms

Ik heb tot dit moment gebruik gemaakt van Sockets voor het versturen van mijn data tussen de Client en de Server. Echter werkt Sockets realtime en zorgt dit ervoor dat bij een refresh van de ander, de nieuwe data ook bij mij wordt toegevoegd. Aangezien het geen realtime applicatie wordt, moet ik er dus voor zorgen dat deze individueel te gebruiken is. Ik kies ervoor om eerst op zoek te gaan naar een eventuele andere manier voor het versturen van data tussen de Client en de Server. Hier kan ik echter geen resultaten bij vinden behalve met het versturen van een formulier. Toen bedacht ik me dat er rooms bestaan in sockets. Iets waar ik bij het vak Real Time Web totaal niet uit was gekomen. Dit maakt het echter wel makkelijker, aangezien ik dan rooms voor 1 persoon kan creëren en dus iedere gebruiker zijn of haar eigen room heeft. Ik besluit dit te proberen en tot mijn verbazing werkt dit. Ik weet niet of alles correct gecodeerd is, dus dat laat ik later nog even controleren.

```js
let users = {}

io.on('connection', (socket) => {
    users[socket.id] = Math.floor(Math.random() * 10000000);
    socket.join(users[socket.id]);

    socket.on('location', async (coordinates) => {
        const stations = await getClosestChargingStation(coordinates);
        const renamedStations = await renameOperatorStations(stations);
        const distancedStations = await getDistanceToStation(renamedStations, coordinates);
        let sortedStations;
        await Promise.all(distancedStations).then(async (stations) => {
            sortedStations = await groupBy(stations, 'operatorName');
        });

        const energySupplierEmission = await getData();
        const sortedEnergySuppliers = await sortEnergySuppliers(energySupplierEmission)
        const nearbyStationsPerSupplier = await connectStationsToSupplier(sortedEnergySuppliers, sortedStations);

        io.to(users[socket.id]).emit('fill-in-data', nearbyStationsPerSupplier);
    });

    socket.on('disconnect', () => {
        delete users[socket.id];
    });
});
```

Aangezien iedere gebruiker verschilt in wat zij over hebben voor het eventueel verder rijden naar een beter laadpaal, geef ik ze de optie om de radius handmatig aan te passen. Hiervoor haal ik alle data op die binnen de radius van 1500 meter valt. Vervolgens geef ik de gebruiker de optie om te kunnen kiezen voor een radius van 250, 500, 1000 of 1500 meter. Hierdoor kunnen de mensen die voorkeur geven aan een specifieke radius, deze doorgeven in de filters. Hieronder is de code voor deze filter terug te vinden.

```js
socket.on('fill-in-data', stations => {
    fillInChargingStations(stations);
    radiusFilter.addEventListener('change', () => {
        fillInChargingStations(stations)
    });
});

const fillInChargingStations = (stations) => {
    return stations.map(station => {
        return Object.keys(station).map(operator => {
            return station[operator].stations.map(stat => {
                if (stat.distance < radiusFilter.value) {
                    let latitude = stat.coordinates.latitude;
                    let longitude = stat.coordinates.longitude;

                    // Create each charging station
                    let chargingStation = document.createElement('a');
                    chargingStation.setAttribute('href', `http://www.google.com/maps/place/${latitude},${longitude}`);
                    chargingStation.setAttribute('target', '_blank');

                    // Create content of each charging station
                    let operatorText = document.createElement('h2');
                    operatorText.textContent = stat.operatorName;
                    let distanceText = document.createElement('p');
                    distanceText.textContent = `${stat.distance} meters`;
                    let sustainabilityScore = document.createElement('p');
                    let sustainabilityValue = station[operator].value;
                    sustainabilityScore.textContent = `Sustainability score: ${sustainabilityValue}%`
                    let button = document.createElement('button');

                    // Append children
                    chargingStation.append(operatorText, distanceText, sustainabilityScore, button);
                    chargingStations.appendChild(chargingStation);
                    return chargingStations;
                }
            });
        });
    });
}
```

### Feedbacksessie

Zoals iedere week is er op de vrijdag weer de mogelijkheid om met de opdrachtgever om de tafel te gaan en te kijken naar de voortgang. Ik vertel in het kort wat ik allemaal in de afgelopen week heb gedaan en wat mijn plannen zijn voor de aankomende week. Zij geven aan dat ze blij verrast zijn met de grote voortgang die mijn medestudenten en ik hebben gemaakt. Ik geef ook een aantal dingen aan waar ik een beetje tegenaan ben gelopen in de afgelopen week en zij geven mij hier tips voor. Ook geven zij aan dat ze hopen dat we allemaal nog een beetje van elkaars werk kunnen onderscheiden, zodat er zoveel mogelijk verschillende dingen worden getoond. Hieronder zijn de aantekeningen te zien die ik heb gemaakt tijdens de feedbacksessie.

```
- Duurzaamheid score baseren op hoeveel de ene energieleverancier beter is dan de ander
- Nu voornamelijk gebouwd om de tekst ‘meters’
    - Lijkt nu alsof het gesorteerd is op meters ipv duurzaamheid
        - Misschien de titel van de anchors hetgeen maken waar op gefilterd is
- Kleuren van de button is nu groen, dus beetje zelfde als groene score
- Wellicht nog kijken naar EV Database
    - Persoonlijk verhaal voor jouw auto
    - Kijken naar oplaad snelheid
    - Onderscheiden van de anderen
```

## Bronnen:

* GeeksforGeeks. (2021, 9 april). Program for distance between two points on earth. Geraadpleegd op 31 mei 2022, van https://www.geeksforgeeks.org/program-distance-two-points-earth/#:%7E:text=For%20this%20divide%20the%20values,is%20the%20radius%20of%20Earth.