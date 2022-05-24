## Week 1:

Tijdens de eerste dag van het project, draait het allemaal om kennismaken met zowel de opdracht voor het project als de opdrachtgever. Voor de kennismaking met de opdrachtgever krijgen wij de optie om op het kantoor van het bedrijf een meeting bij te wonen. Hier krijgen wij extra informatie over de user stories die ons zijn gegeven, maar ook over de data waar wij toegang tot krijgen. Ik moet zeggen dat de dat data nog allemaal vrij ingewikkeld eruit ziet en met enkel de uitleg begrijp ik er nog weinig van. Aangezien ik ook nog niet weet wat ik erover moet vragen, besluit ik om er de volgende dagen eerst zelf mee aan de slag te gaan.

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
```

## Bronnen:

Locatievoorzieningen aanzetten:
* https://www.codeunderscored.com/how-to-get-a-user-location-using-html-and-javascript/#:~:text=To%20get%20the%20user's%20current%20location%2C%20we%20need%20to%20use,get%20the%20location%20using%20Javascript.