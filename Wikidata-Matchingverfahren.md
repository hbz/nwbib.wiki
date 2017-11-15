Um wie [hier](https://github.com/hbz/nwbib/wiki/Neukonzeption-der-Raumsystematik) beschrieben, Wikidata für die Ortsverschlagwortung in der NWBib benutzen zu können, müssen zunächst die in der NWBib enthaltenen Textstrings (derzeit in lobid im [Feld "coverage"](http://www.lobid.org/resources/search?q=coverage:*) enthalten) auf Wikidata-Einträge gematcht werden. Auf dieser Wikiseite wird das Verfahren sowie seine Ergebnisse beschrieben.

## Das Matching-Verfahren

Im hbz wurde für das Matching folgendes Verfahren entwickelt:

1. Alle Verwaltungseinheiten in NRW werden per SPARQL mit dieser [Query](http://tinyurl.com/y8rpexfm) aus Wikidata abgezogen. 
2. Mit den Wikidata-Enträgen aus 1.) wird ein Elasticsearch-Index gebaut, in dem sich folgende Informationen wiederfinden: Wikidata-ID, Name und Aliasse des Eintrags (nur die deutschsprachigen), Geokoordinaten sowie der Name der übergeordneten Verwaltungseinheit. Ein Beispiel:
```json
{
  "spatial":{
    "type":"Location",
    "id":"http://www.wikidata.org/entity/Q2899",
    "label":"Mülheim an der Ruhr",
    "geo":{
      "lat":51.428333333333,
      "lon":6.8788888888889
    }
  },
  "aliases":[
    {
      "language":"de",
      "value":"Mülheim/Ruhr"
    }
  ],
  "locatedIn":{
    "language":"de",
    "value":"Regierungsbezirk Düsseldorf"
  }
}
```
3. Beim Aufbau des lobid-Indexes wird der Suchindex aus 2.) mit den Orts-Texteinträgen aus der NWBib abgefragt. Das erste Ergebnis wird – soweit es einen Score von > x hat – in die lobid Daten übernommen. Beispiel:
```json
{
  "id":"http://lobid.org/resources/HT019410603#!",
  "coverage":[
    "Mülheim an der Ruhr"
  ],
  "spatial":[
    {
      "type":"Location",
      "id":"http://www.wikidata.org/entity/Q2899",
      "label":"Mülheim an der Ruhr",
      "geo":{
        "lat":51.428333333333,
        "lon":6.8788888888889
      }
    }
  ]
}
```

Bei der schrittweisen Verbesserung des Verfahrens wurde die Gewichtung der einzelnen Felder angepasst. Momentan sieht diese wie folgt aus: @Pascal, bitte ergänzen

## Ergebnis

Die Ergebnisse sind zu einem großen Teil sehr zufriedenstellend. Wir gehen davon aus, dass Matchings mit einem Score >4 automatisch vollzogen werden können. 