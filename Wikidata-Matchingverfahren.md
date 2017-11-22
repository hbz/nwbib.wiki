Um wie [hier](https://github.com/hbz/nwbib/wiki/Neukonzeption-der-Raumsystematik) beschrieben, Wikidata für die Ortsverschlagwortung in der NWBib benutzen zu können, müssen zunächst die in der NWBib enthaltenen Textstrings (derzeit in lobid im [Feld "coverage"](http://www.lobid.org/resources/search?q=coverage:*) enthalten) auf Wikidata-Einträge gematcht werden. Auf dieser Wikiseite wird das dabei angewendete Verfahren sowie seine Ergebnisse beschrieben.

## Das Matching-Verfahren

Im hbz wurde für das Matching folgendes Verfahren entwickelt:

1. Alle Verwaltungseinheiten in NRW werden per SPARQL mit [dieser Query](https://github.com/hbz/lobid-resources/blob/master/src/main/resources/getNwbibSubjectLocationsAsWikidataEntities.txt) aus Wikidata abgezogen. 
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
  "hits":{
    "total":48,
    "max_score":3.2808776,
    "hits":[
      {
        "_id":"Q2899",
        "_score":3.2808776,
        "_source":{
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
      }
    ]
  }
}
```
### Gewichtung

Bei der schrittweisen Verbesserung des Verfahrens wurde die Gewichtung der einzelnen Felder angepasst. Momentan wird das Label etwa doppelt so stark gewichtet wie das Label der übergeordneten Einheit, das wiederum doppelt so stark gewichtet ist wie die Aliasse (siehe die momentane [ElasticSearch-Indexing-Konfiguration](https://github.com/hbz/lobid-resources/blob/591e557416be78bf2b07f391478d1319176aaef9/src/main/java/org/lobid/resources/ElasticsearchIndexer.java#L208)).

## Ergebnis

### Abdeckung

Mit diesem Matchingverfahren und einem Mindestscore (von derzeit 0,4) wird von den 287.093 [NWBib-Titeln mit coverage-Feld](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3Acoverage) 284.375 Titeln ein [Wikidata-Eintrag zugeordnet](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3Acoverage+AND+_exists_%3Aspatial), das sind über 99%. Die Matchings sind dokumentiert in einer [CSV-Datei](http://stats.lobid.org/scoreCoverageCsv_alleWerte.csv), die alle gematchten Strings, deren Vorkommen in den Daten, die gematchtete QID und den Score enthält.

Es gibt **2718 [Titel ohne Wikidata-Match](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3Acoverage+AND+NOT+_exists_%3Aspatial)** (572 Textstrings). [Hier](https://gist.github.com/acka47/6f920f8852a2561553466b783c43915d) eine Liste der nicht gematchten Textstrings nach der Häufigkeit ihres Vorkommens in NWBib-Titeln sortiert. Hier einige Gründe für das nicht stattgefundene Matching:

1. Viele der Textstrings aus dem oberen Teil der Liste beziehen sich auf Abteien/Klöster und Schlösser, weshalb es nur richtig ist, dass kein Matching stattfindet.
2. Andere beziehen sich auf Ortsteile, die nicht in Wikidata vorhanden sind, z.B. "Ahlintel", "Raestrup".
3. Wieder andere beziehen sich auf Ortschaften, die in Wikidata vorhanden sind, allerdings nicht so typisiert und mit "liegt in Verwaltungseinheit"-Information versehen, dass sie mit der oben genannten SPARQL-Query abgedeckt ist. Beispiel: ["Zwillbrock"](http://www.wikidata.org/entity/Q153919), wo als Typ "Ortsteil" ergänzt werden müsste, damit es in den Geoindex kommt.

### Übersicht

Diese Übersicht basiert auf der oben genannten [CSV-Tabelle](http://stats.lobid.org/scoreCoverageCsv_alleWerte.csv).

|   | Score  | Anzahl Strings | Vorkommen in NWBib |
|---|---|---|---|
|   | <3  | 1312  | 9.988  |
|   | 3-4  | 222 | 14.204  |
|   | ≥4  | 5820  | 280.189|
| **Summe**  |  |  7212 | 304.381  |

### Bewertung

Die Ergebnisse sind zu einem großen Teil sehr zufriedenstellend. Wir gehen davon aus, dass Matchings mit einem Score >4 automatisiert übernommen werden können. Eine Ausnahme sind Landkreise, wo aufgrund unseres Matchingverfahrens derzeit die Ortschaft bevorzugt wird, die denselben Namen wie der Kreis hat (z.B. "Landkreis Euskirchen"). Wir arbeiten an einer Lösung (siehe das entsprechende [Ticket](https://github.com/hbz/lobid-resources/issues/627)).

Wir haben alle Matchings von Strings mit einem Vorkommnis in NWBib-Titeln von ≥20 überprüft. Derzeit ist der höchste Score eines nicht (ganz) korrekten Matchings – die genannte Landkreisproblematik ausgenommen – 3,88. Das Problem ist hier aber nicht das Verfahren, sondern dass es schlicht keinen vollständig zum String passenden Eintrag in Wikidata gibt. (In diesem Fall wurde "Köln-Süd" auf [Altstadt-Süd, Köln](https://www.wikidata.org/wiki/Q3007) gematcht, was ja nicht unbedingt falsch ist. Es gibt einfach keine Verwaltungseinheit names "Köln-Süd", weshalb der Match eigentlich besser nicht sein kann.) 

Das heißt, dass ein niedriger Matchingscore Hinweis auf Strings sein kann, zu denen es – aus verschiedenen Gründen – keinen passenden Wikidata-Eintrag einer Verwaltungseinheit in NRW gibt.

### Fehlerarten

[Hier](https://gist.github.com/acka47/0b43b5a382d313412235124003480a6a) finden sich 31 kommentierte Beispiele von Mismatches. Die Liste ist das Ergebnis einer Begutachtung aller Matchings mit einem Score <4 und einem mindestens zwanzigfachen Vorkommen der gematchten Strings in der NWBib. Bei den inkorrekten Matchings lassen sich folgende 4 Fälle unterscheiden:

1. Der NWBib-Eintrag bezieht sich auf etwas, das keine Verwaltungseinheit (mehr) ist. Beispiele: "Wanne-Eickel" und "Höxter Corvey" (ehemalige Benediktinerabtei und Schloss) (17 Fälle)
2. Der NWBib-Eintrag bezieht sich auf Stadtbezirke, die als einzige Verwaltungseinheiten nicht aus Wikidata zum Matching herangezogen werden, da sie eigentlich in der NWBib nicht zur Ortsverschlagwortung genutzt werden. Beispiel: "Bonn Bad Godesberg" (11 Fälle) 
3. Der NWBib-Eintrag bezieht sich auf einen Ortsteil, der keinen Wikidata-Eintrag hat. Beispiel: "Rheine-Bentlage" (8 Fälle)
5. Unklare Problematik . Ein Fall: "Menden (Rheinland)"