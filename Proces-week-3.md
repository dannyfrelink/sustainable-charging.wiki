Bij de [feedbacksessie van vorige week](https://github.com/dannyfrelink/sustainable-charging/wiki/Week-2:#feedbacksessie) kwamen we tot de conclusie dat de sortering een beetje gek was. De laadpalen waren gesorteerd per leverancier, maar de afstanden stonden vervolgens random door elkaar. Ik besloot dus om nadat de laadpalen per leverancier gesorteerd waren, ik ze vervolgens op afstand van laag naar hoog wil sorteren. Hieronder is te zien hoe ik dit gedaan heb.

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

### Review sessies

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

### Nieuwe layout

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

### Feedbacksessie:

Net zoals alle andere weken eindig ik de week met een feedbacksessie met de opdrachtgever. De afgelopen week heb ik vooral kunnen werken aan het design van mijn project, dus dit is ook hetgeen wat ik aan hen presenteer. Ik vertel over de aanpassingen ik heb gedaan en waarom ik deze heb doorgevoerd. Zij reageren redelijk positief over mijn aanpassingen, maar uiteraard zijn er wel nog wat op- en aanmerkingen. Dit brengt mij op meerdere ideeën waar ik volgende week weer verder mee aan de slag kan. Hieronder zijn mijn aantekeningen van de feedbacksessie te vinden.

```
- Misschien met kleuren onderscheiden
    - ‘Station #’ zegt niet zoveel
    - Hoe kan je een overzicht presenteren met content die ook een betekenis heeft
- Coordinaten misschien omzetten naar straatnaam?
    - https://positionstack.com/
- Availability wellicht weergeven met kleuren
- De app heet sustainable charge
    - Dus dan zou het wel logisch zijn om iets over de duurzaamheid per laadpaal te zeggen
- Wellicht als startpositie een plaats tonen
    - Keuze om huidige locatie te gebruiken
- Misschien nog iets met een verhaal doen bij hoe vuil de laadpaal is
    - Wellicht doen bij de tijdstippen
```