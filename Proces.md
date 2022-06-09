## Week 1:

Tijdens de eerste dag van het project, draait het allemaal om kennismaken met zowel de opdracht voor het project als de opdrachtgever. Voor de kennismaking met de opdrachtgever krijgen wij de optie om op het kantoor van het bedrijf een meeting bij te wonen. Hier krijgen wij extra informatie over de user stories die ons zijn gegeven, maar ook over de data waar wij toegang tot krijgen. Ik moet zeggen dat de data nog allemaal vrij ingewikkeld eruit ziet en met enkel de uitleg begrijp ik er nog weinig van. Aangezien ik ook nog niet weet wat ik erover moet vragen, besluit ik om er de volgende dagen eerst zelf mee aan de slag te gaan. Voor het einde van de dag maak ik ook nog een [debriefing](https://github.com/dannyfrelink/sustainable-charging/wiki/Debriefing) van de opdracht.

Dag twee besluit ik te besteden aan het doorspitten van de data die wij van de opdrachtgever hebben gekregen. Ik begin met het bekijken van alle data die er is. Dit zijn namelijk vier verschillende databronnen. Zij hebben met Codesandbox een voorbeeld gemaakt van hoe wij toegang kunnen krijgen tot deze data. Ik neem deze code over in mijn code-editor om te kijken of het mij ook lukt om deze data tot mijn beschikking te krijgen. Dit lukt mij redelijk (zie code hieronder).

```js
const InfluxDatabase = require('@influxdata/influxdb-client');
const InfluxDB = InfluxDatabase.InfluxDB;
const client = new InfluxDB({ url: INFLUXDB_URL, token: INFLUXDB_KEY });
const queryApi = client.getQueryApi(INFLUXDB_ORG);

const groupBy = (items, prop) => {
    return items.reduce((out, item) => {
        const value = item[prop];
        out[value] = out[value] || [];
        out[value].push(item);
        return out;
    }, {});
};

async function getData() {
    const query = `from(bucket: "providers")
    |> range(start: -28h, stop: -24h)
    |> filter(fn: (r) => r["_measurement"] == "past_providers")`;

    try {
        const rows = await queryApi.collectRows(query);
        const data = Object.entries(groupBy(rows, "_field"));
        return data;
    } catch (error) {
        console.error(error);
        return [];
    }
}
getData()
```

Nu ik weet dat het mij redelijk lukt om toegang te hebben tot de data, besluit ik eens om te gaan kijken naar welke data ik dan allemaal zou willen gebruiken. Dit doe ik door allereerst een keuze te maken tussen de User Stories die ons zijn gegeven. Het lijkt mij leuk om de gebruiker te helpen bij het zoeken van de beste laadpaal. Hiervoor ga ik dus op zoek naar een laadpaal waar de gebruiker het meest duurzaam kan opladen. Ik zou de gebruiker graag ook de mogelijkheid willen geven om te kunnen zien op welk tijdstip zij het beste kunnen opladen. Ik besluit om alles wat in mij opkomt op papier te zetten, zodat ik dit altijd als optie kan gebruiken. Hieronder zijn de resultaten hiervan te vinden.

```
Landkaart met laadpalen
- Manier van aangeven welke het gunstigst zijn
    - Wellicht met kleuren
- Misschien iets met locatievoorzieningen

Locatievoorzieningen aanzetten
- Alleen de palen die niet bezet zijn tonen
- Op basis van coördinaten de laadpalen in de buurt zoeken
    - Zelf een radius laten instellen
    - Optie om te sorteren op duurzaamheid of afstand
        - Duurzaamheid bepalen op energieleverancier
        - Standaard op duurzaamheid zetten
    - Met een klik geleid worden naar Google Maps
        - Coördinaten van de laadpaal dan invullen
    - Ook een optie geven om te kijken wat de gunstigste tijden zijn om je auto op te laden
        - Wellicht een melding in het scherm geven als het op dit moment ongunstig is
        - Vanaf een uur vooruit t/m 24 uur verder kijken wat de beste tijdstippen zijn
    - Timer toevoegen die om de zoveel minuten automatisch de pagina refresht en de nieuwe dichtstbijzijnde laadpalen laat zien.
        - Pop up of de gebruiker daadwerkelijk wilt refreshen of niet
        - Ook mogelijkheid geven om handmatig te refreshen

```

Voor mijn prototype wil ik een lijst gaan maken waarop alle laadpalen die bij jou in de buurt zijn, te zien zijn. Hiervoor moet ik data gaan ophalen, waarmee laadpalen worden opgehaald, gebaseerd op hun coördinaten. Hierdoor kan ik met de locatievoorzieningen die ik wil aanzetten, ervoor zorgen dat de laadpalen bij jou in de buurt worden opgezocht. Ik doe dit door de coördinaten licht af te laten wijken van de coördinaten van jouw positie. Hieronder is te zien hoe ik met locatievoorzieningen de latitude en de longitude van de gebruiker weet te krijgen. (Agarwal, 2020) Daaronder is te zien hoe ik op basis van deze latitude en longitude de data ophaal die op dit moment relevant is.

### Locatievoorzieningen:
```js
function getLocation() {
    if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(showPosition, showError);
    } else {
        div.innerHTML = 'The Browser Does not Support Geolocation';
    }
}

function showPosition(position) {
    const latitude = position.coords.latitude;
    const longitude = position.coords.longitude;
    socket.emit('location', { latitude, longitude })
    div.innerHTML = 'Latitude: ' + latitude + '<br>Longitude: ' + longitude;
}

function showError(error) {
    if (error.PERMISSION_DENIED) {
        div.innerHTML = 'The User have denied the request for Geolocation.';
    }
}
getLocation();
```

### Data ophalen
```js
async function getClosestChargingStation(coordinations) {
    const latitude = coordinations.latitude;
    const longitude = coordinations.longitude;

    const url = `https://ui-map.shellrecharge.com/api/map/v2/markers/${longitude - 0.03}/${longitude + 0.03}/${latitude - 0.03}/${latitude + 0.03}/15`;
    let dataSet = null;

    await fetch(url)
        .then(res => res.json())
        .then(data => dataSet = data)
        .catch(err => console.log(err))

    const availableStations = dataSet.filter(data => {
        return data.status == 'Available'
    });

    io.emit('fill-in-data', availableStations)
}
```

Ook maak ik alvast een klein beginnetje aan het weergeven van de opgehaalde data. Ik doe dit door met sockets de data vanaf de server te versturen naar de client. Vervolgens maak ik voor nu in de client simpel telkens een list item aan die ik dan vervolgens aan een `ul` weer toevoeg. Voor nu gebruik ik even te naam van de operator voor het testen en dit werkt. Ook voeg ik alvast wat styling toe. Aangezien wij het concept maken voor Green Caravan, dacht ik eraan om hen als style guide te gebruiken. Voor nu maak ik dus gebruik van hun kleuren en font.

### Data op browser tonen
```js
socket.on('fill-in-data', data => {
    data.forEach(d => {
        let chargingStation = document.createElement('li');
        chargingStation.innerHTML = d.operatorName;
        chargingStationsUl.appendChild(chargingStation);
    })
})
```

## Week 2:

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

## Week 3:

Bij de feedbacksessie van vorige week kwamen we tot de conclusie dat de sortering een beetje gek was. De laadpalen waren gesorteerd per leverancier, maar de afstanden stonden vervolgens random door elkaar. Ik besloot dus om nadat de laadpalen per leverancier gesorteerd waren, ik ze vervolgens op afstand van laag naar hoog wil sorteren. Hieronder is te zien hoe ik dit gedaan heb.

```js
let sortedStationsOperator;
await Promise.all(distancedStations).then(async (stations) => {
    sortedStationsOperator = await groupBy(stations, 'operatorName');
});
let sortedStations = {}
await Object.keys(sortedStationsOperator).map(operator => {
    sortedStationsOperator[operator].sort((a, b) => {
        return a.distance - b.distance
    });
    return sortedStations[operator] = sortedStationsOperator[operator]
});
```

De rest van de dag heb ik mij grotendeels gericht op de styling van het project. Ik was niet helemaal tevreden over de duurzaamheid score die ik had gegeven aan de laadpalen. Bij het overleg met de opdrachtgever kwam naar voren dat ik wellicht de scores kon baseren op het vergelijken van de leveranciers met elkaar. Dit heeft te maken met dat als een gebruiker zijn auto moet opladen, hij of zij moet weten waar dit op dit moment het beste kan. Dan heeft het geen zin om te zeggen dat je nu totaal niet moet opladen. Ik besluit om met percentages te gaan werken voor nu. Met deze percentage heeft de beste leverancier op dit moment, in een radius van 1500 meter, een score van 100%. Alle andere leveranciers krijgen vervolgens een score die vergeleken wordt met deze best scorende leverancier.

```js
const fillInChargingStations = (stations) => {
    const baseValue = Object.values(stations[0])[0].value;

    return stations.map(station => {
        return Object.keys(station).map(operator => {
            return station[operator].stations.map(stat => {
                if (stat.distance < radiusFilter.value) {
                    let sustainabilityValue = station[operator].value;
                    sustainabilityScore.textContent = `Sustainability score: ${Math.round(baseValue / sustainabilityValue * 100)}%`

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

Ik begin ook wat te experimenteren met de layout van mijn project. Ik heb meerdere filters in mijn project en wil ook nog het één en ander aan extra informatie tonen. Om het makkelijk te maken, besluit ik een footer toe te voegen die fungeert als navigatiebalk. Hierin zet ik meerdere iconen die allemaal naar een ander onderdeel linken. Ook maak ik voor het openen van de filters een pop-up die in het scherm tevoorschijn komt. Hierin zet ik alle informatie en opties om aan te passen. Met het kruisje kan je deze pop-up vervolgens sluiten.

Nieuw design               |  Pop-up filters
:-------------------------:|:-------------------------:
![Nieuw design](https://github.com/dannyfrelink/sustainable-charging/blob/main/public/images/new-design.png) | ![Pop-up filters](https://github.com/dannyfrelink/sustainable-charging/blob/main/public/images/pop-up-filters.png)

De volgende dag was het tijd voor de code en design reviews met de docenten op school. Ik begin de dag met de code review met Robert Spier. Ik leg in het kort uit waar ik mee bezig ben en laat het één en ander van mijn project zien. Over het algemeen is hij prima tevreden met het project. Hij wijst mij voornamelijk op een aantal dingen waar ik rekening mee moet houden. Wat als sommige dingen niet ondersteund worden? Heb je daar wel over nagedacht? Hieronder is alle feedback van de code review op een rijtje gezet.

```
- Wat als dingen niet ondersteund worden
    - Aparte link voor geolocation
    - Worden sockets ondersteund
        - Wat als sockets failen
- Misschien met kaart een pin laten droppen als geolocation wordt ondersteund
    - Daar dan de latitude en longitude uithalen
- Sorteren bij Filters?
    - Beter preference noemen
```

Voor de design review heb ik mij ingeschreven bij Koop Reynders. Koop is ook mijn coach, maar ik kon de dag ervoor niet bij de coach gesprekken zijn. Vandaar dat ik mijn review vandaag bij hem besluit te doen. Ik heb als vraag of hij wellicht een beter idee heeft voor het aangeven van de duurzaamheid score. Hij kan ook niet perse een geniale oplossing verzinnen, maar wijst mij erop dat het goed is om gewoon meerdere versies te maken. Hierdoor kan je kijken wat het meest bevalt bij zowel mij als de opdrachtgever. Verder wijst hij mij ook nog op een aantal dingen waar ik zelf nog niet bij stil had gestaan. Dit geeft mij weer nieuwe inzichten om voor de aankomende tijd mee door te gaan.

```
- Waar ben ik
    - Nu nergens aangegeven
- Hoeveel resultaten zijn er op dit moment
- Koop heeft haat aan pop-up
    - Ook zero state zonder pop-up
    - Gewoon inline tekst toevoegen
- Nu mega lange lijst van dezelfde leveranciers
    - Misschien per leverancier groeperen
        - Aantal resultaten benoemen in de groepering
        - Bij klikken gelinkt worden naar laadpalen voor deze leverancier
```

Zoals ik al zei, ben ik op vele nieuwe inzichten gebracht na de review sessies van gisteren. Ik begin vandaag dan ook met een doel voor ogen dat ik de styling voor een groot deel wil omgooien. Ik begin met mijn filter button en de toekomstige functie dat ik de gebruiker inzicht wil geven in welk tijdstip het beste is. Hiervoor verwijder ik mijn buttons in de footer en voeg ik mijn buttons in mijn header toe. Hieronder is vervolgens te zien hoe ik de secties open klap en weer dicht klap als een ander wordt geopend of opnieuw op de button wordt geklikt.

```js
const openTimes = document.querySelector('#open_times');
const openFilters = document.querySelector('#open_filters');
const filters = document.querySelector('#filters');
const times = document.querySelector('#times');

openFilters.addEventListener('click', () => {
    openFilters.classList.toggle('active');
    filters.classList.toggle('hidden');

    if (openFilters.classList[0] === 'active') {
        openTimes.classList.remove('active');
        times.classList.add('hidden');
    }
});

openTimes.addEventListener('click', () => {
    openTimes.classList.toggle('active');
    times.classList.toggle('hidden');

    if (openTimes.classList[0] === 'active') {
        openFilters.classList.remove('active');
        filters.classList.add('hidden');
    }
});
```

Vervolgens ga ik verder met het omzetten van mijn artikelen. Voorlopig zijn het allemaal `anchor` tags die rechtstreeks linken naar de laadpaal op Google Maps. Echter bracht Koop mij op het idee om de artikelen open te klappen. Hierdoor kan je een beetje basis informatie op het beginscherm tonen en vervolgens extra informatie over de laadpaal tonen wanneer het open geklapt is. Aangezien ik nog steeds wil linken naar Google maps, voeg ik de optie om te navigeren naar de laadpaal ook toe aan het open geklapte menu. Ook ben ik niet helemaal tevreden met welke content ik waar heb geplaatst. Ik besluit dus om de layout van mijn artikelen te herstructureren. Hierdoor maak ik mijn layout iets netter en overzichtelijker voor de gebruiker.

```js
const fillInChargingStations = (stations) => {
    return stations.map(station => {
        return Object.keys(station).map(operator => {
            return station[operator].stations.map(stat => {
                if (stat.distance < radiusFilter.value) {
                    let latitude = stat.coordinates.latitude;
                    let longitude = stat.coordinates.longitude;

                    // Create all elements
                    let chargingStation = document.createElement('article');
                    let chargingStationID = document.createElement('h2');
                    let distance = document.createElement('p');
                    let button = document.createElement('button');
                    let extraInfoContainer = document.createElement('div');
                    let operatorName = document.createElement('p');
                    let providerName = document.createElement('p');
                    let sustainabilityScore = document.createElement('p');
                    let availability = document.createElement('p');
                    let maxPower = document.createElement('p');
                    let startRoute = document.createElement('a');

                    // Create content of each charging station
                    chargingStationID.textContent = `Station #${stat.uniqueKey.split('_')[0]}`;
                    distance.textContent = `${stat.distance} meters`;
                    button.textContent = 'i';

                    // Extra information (displays on click article)
                    extraInfoContainer.setAttribute('id', 'extra_info_container');
                    extraInfoContainer.classList.add('hidden');
                    operatorName.textContent = `Operator: ${stat.operatorName}`;
                    providerName.textContent = `Provider: ${stat.provider}`;
                    let sustainabilityValue = station[operator].value;
                    sustainabilityScore.textContent = `Sustainability score: ${Math.round(baseValue / sustainabilityValue * 100)}%`
                    availability.textContent = `Current status: ${stat.status}`
                    maxPower.textContent = `Maximum charging power: ${stat.maxPower}kW`
                    startRoute.setAttribute('href', `http://www.google.com/maps/place/${latitude},${longitude}`);
                    startRoute.setAttribute('target', '_blank');
                    startRoute.textContent = 'Start route';

                    // Open and close extra info of article
                    chargingStation.addEventListener('click', (e) => {
                        if (e.target.tagName.toLowerCase() !== 'a') {
                            extraInfoContainer.classList.toggle('hidden');
                        }
                    });

                    // Append children
                    extraInfoContainer.append(operatorName, providerName, sustainabilityScore, availability, maxPower, startRoute);
                    chargingStation.append(chargingStationID, distance, button, extraInfoContainer);
                    chargingStations.appendChild(chargingStation);
                    return chargingStations;
                }
            });
        });
    });
}
```

Nadat ik alle content had geschreven kon ik verder gaan met het vormgeven van mijn content. Ook hiervoor heb ik al het één en ander in gedachte en ik besluit dus om gelijk aan de slag te gaan. Stapsgewijs werk ik aan de vormgeving van de filters, artikelen, buttons, drop-downs, etc. Ook voeg ik nog wat extra feedback voor de gebruiker toe. Denk hierbij aan het totaal aantal resultaten van de filteropdracht. Hieronder is de nieuwe styling van mijn project in twee foto's te zien.

Nieuw drop-down design     |  Open filters
:-------------------------:|:-------------------------:
![Nieuw drop-down design](https://github.com/dannyfrelink/sustainable-charging/blob/main/public/images/drop-down-design.png) | ![Open filters](https://github.com/dannyfrelink/sustainable-charging/blob/main/public/images/open-filters.png)

## Bronnen:

### Locatievoorzieningen aanzetten:
* Agarwal, R. (2020, 2 december). How to get a User Location using HTML and Javascript. Code Underscored. Geraadpleegd op 24 mei 2022, van https://www.codeunderscored.com/how-to-get-a-user-location-using-html-and-javascript/#:%7E:text=To%20get%20the%20user’s%20current%20location%2C%20we%20need%20to%20use,get%20the%20location%20using%20Javascript.

### Afstand naar laadpalen berekenen:
* GeeksforGeeks. (2021, 9 april). Program for distance between two points on earth. Geraadpleegd op 31 mei 2022, van https://www.geeksforgeeks.org/program-distance-two-points-earth/#:%7E:text=For%20this%20divide%20the%20values,is%20the%20radius%20of%20Earth.