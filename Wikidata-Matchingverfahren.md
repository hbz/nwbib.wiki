Um wie [hier](https://github.com/hbz/nwbib/wiki/Neukonzeption-der-Raumsystematik) beschrieben, Wikidata für die Ortsverschlagwortung in der NWBib benutzen zu können, müssen zunächst die in der NWBib enthaltenen Textstrings (derzeit in lobid im [Feld "coverage"](http://www.lobid.org/resources/search?q=coverage:*) enthalten) auf Wikidata-Einträge gematcht werden. Auf dieser Wikiseite wird das dabei angewendete Verfahren sowie seine Ergebnisse beschrieben.

## Das Matching-Verfahren

Im hbz wurde für das Matching folgendes Verfahren entwickelt:

1. Alle Verwaltungseinheiten in NRW werden per SPARQL mit [dieser Query](https://github.com/hbz/lobid-resources/blob/master/src/main/resources/getNwbibSubjectLocationsAsWikidataEntities.txt) aus Wikidata abgezogen. 
2. Mit den Wikidata-Enträgen aus 1.) wird ein Elasticsearch-Index gebaut, in dem sich folgende Informationen wiederfinden: Wikidata-ID, Name und Aliasse des Eintrags (nur die deutschsprachigen), Geokoordinaten sowie der Name der übergeordneten Verwaltungseinheit. Ein Beispiel:
```json
{
  "hits":{
    "total":106,
    "max_score":14.317446,
    "hits":[
      {
        "_index":"geo_nwbib-20171230-153011",
        "_type":"wikidata-geo",
        "_id":"Q897382",
        "_score":14.317446,
        "_source":{
          "spatial":{
            "type":"Location",
            "id":"http://www.wikidata.org/entity/Q897382",
            "label":"Ehrenfeld",
            "geo":{
              "lat":50.9464,
              "lon":6.91833
            }
          },
          "aliases":[
            {
              "language":"de",
              "value":"Köln/Ehrenfeld"
            },
            {
              "language":"de",
              "value":"Köln-Ehrenfeld"
            }
          ],
          "locatedIn":{
            "language":"de",
            "value":"Köln-Ehrenfeld"
          }
        }
      }
    ]
  }
}
```
3. Beim Aufbau des lobid-Indexes wird der Suchindex aus 2.) mit den Orts-Texteinträgen aus der NWBib abgefragt. Das erste Ergebnis wird – soweit es einen Score von > x hat – in die lobid Daten übernommen.

### Gewichtung

Bei der schrittweisen Verbesserung des Verfahrens wurde die Gewichtung der einzelnen Felder angepasst. Momentan wird das Label etwa fünfmal so stark gewichtet wie variante Name, die wiederum doppelt so stark gewichtet sind wie das Label der übergeordneten Einheit (siehe die momentane [ElasticSearch-Indexing-Konfiguration](https://github.com/hbz/lobid-resources/blob/0f529501afa5e1aaf0fc3d4d7f0e53d3754bf698/src/main/java/org/lobid/resources/ElasticsearchIndexer.java#L215-L217)).

## Ergebnis

### Abdeckung

Mit diesem Matchingverfahren und einem Mindestscore wird von den 289.607 [NWBib-Titeln mit coverage-Feld](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3Acoverage) 287.242 Titeln ein [Wikidata-Eintrag zugeordnet](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3Acoverage+AND+_exists_%3Aspatial), das sind über 99%. Die Matchings sind dokumentiert in einer [CSV-Datei](http://stats.lobid.org/scoreCoverageCsv_alleWerte.csv), die alle gematchten Strings, deren Vorkommen in den Daten, die gematchtete QID und den Score enthält.

Es gibt 2365 [Titel ohne Wikidata-Match](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3Acoverage+AND+NOT+_exists_%3Aspatial)** (1014 Textstrings). [Hier](https://gist.github.com/acka47/6f920f8852a2561553466b783c43915d) eine Liste der nicht gematchten Textstrings nach der Häufigkeit ihres Vorkommens in NWBib-Titeln sortiert. Die Ursache von Nicht-Matchings ist zumeist, dass die entsprechende Einheit nicht (mehr) eine von den administrativen Einheiten ist, die für das Matching von Wikidata geholt werden (Regierungsbezirk, Landkreis, kreisfreie Stadt, Gemeinde, Ortsteil, Stadtteil von Düsseldorf oder Köln) oder dass es schlicht keinen entsprechenden Wikidata-Eintrag gibt. Unten gibt es eine strukturierte Übersicht über die Ursachen für ein nicht erfolgtes Matching.

### Bewertung

Die Ergebnisse sind zu einem großen Teil sehr zufriedenstellend. Wir gehen davon aus, dass die meisten Matchings automatisiert übernommen werden können. Eine Ausnahme sind Landkreise, wo aufgrund unseres Matchingverfahrens derzeit die Ortschaft bevorzugt wird, die denselben Namen wie der Kreis hat (z.B. "Landkreis Euskirchen"). Wir arbeiten an einer Lösung (siehe das entsprechende [Ticket](https://github.com/hbz/lobid-resources/issues/627)).

Wir haben alle Matchings von Strings mit einem Vorkommnis in NWBib-Titeln von ≥20 überprüft. Derzeit ist der höchste Score eines nicht (ganz) korrekten Matchings – die genannte Landkreisproblematik ausgenommen – 3,88. Das Problem ist hier aber nicht das Verfahren, sondern dass es schlicht keinen vollständig zum String passenden Eintrag in Wikidata gibt. (In diesem Fall wurde "Köln-Süd" auf [Altstadt-Süd, Köln](https://www.wikidata.org/wiki/Q3007) gematcht, was ja nicht unbedingt falsch ist. Es gibt einfach keine Verwaltungseinheit names "Köln-Süd", weshalb der Match eigentlich besser nicht sein kann.) 

Das heißt, dass ein niedriger Matchingscore Hinweis auf Strings sein kann, zu denen es – aus verschiedenen Gründen – keinen passenden Wikidata-Eintrag einer Verwaltungseinheit in NRW gibt.

### Fehlerarten

#### Stadtbezirke

- Duisburg-Hamborn -> https://www.wikidata.org/wiki/Q512233
- Dotmund-Nord -> https://www.wikidata.org/wiki/Q2326748
- Uentrop <Hamm, Westfalen> -> https://www.wikidata.org/wiki/Q1573617
- (Aachen-)Laurensberg -> https://www.wikidata.org/wiki/Q1808050
- DUisburg-Walsum -> https://www.wikidata.org/wiki/Q449632
- Velbert-Neviges -> https://www.wikidata.org/wiki/Q1982226
- Aachen-Haaren -> https://www.wikidata.org/wiki/Q1566490
- Aachen-Eilendorf

#### Klöster

- "Graefenthal <Goch>" und "Goch-Gräfenthal"
"-> https://www.wikidata.org/wiki/Q876087
- Rees-Schledenhorst -> https://www.wikidata.org/wiki/Q1775996

#### Burgen & Schlösser

- Weilerswist-Vernich -> https://www.wikidata.org/wiki/Q1012061
- Groß Vernich -> https://www.wikidata.org/wiki/Q1012061
- Aspel, Rees -> https://de.wikipedia.org/wiki/Haus_Aspel
- Rüthen-Körtlinghausen -> https://www.wikidata.org/wiki/Q1595804
- Reuschenberg <Elsdorf, Erftkreis> -> https://www.wikidata.org/wiki/Q15790363

#### Bauernschaften

- Tungerloh-Pröbsting -> Bauernschaft, siehe https://www.wikidata.org/wiki/Q43161685
- Ostendorf <Horstmar> -> https://www.wikidata.org/wiki/Q20181706
- Gescher-Estern -> https://www.wikidata.org/wiki/Q43161686
- Höven <Rosendahl, Coesfeld> -> https://www.wikidata.org/wiki/Q1579537

#### Wohnplätze

- Erkrath-Neandertal -> https://www.wikidata.org/wiki/Q47012158

#### Stadtviertel

- Moosfelde -> https://www.wikidata.org/wiki/Q18629264

#### Sonstiges

- "Engelskirchen-Braunswerth" -> Villa, siehe https://www.wikidata.org/wiki/Q15852896
- Köln-Michaelshoven -> Diakonie, siehe https://www.wikidata.org/wiki/Q1208265
- Wuppertal-Burgholz ->  Wald: https://www.wikidata.org/wiki/Q1355524
- Halle-Tatenhausen -> Wald/Naturschutzgebiet: https://www.wikidata.org/wiki/Q2395497
- Viersen-Johannistal -> Klinik: https://de.wikipedia.org/wiki/Heil-_und_Pflegeanstalt_S%C3%BCchteln-Johannistal_%E2%80%93_Abteilung_Waldniel
- Solingen-Rupelrath -> Pfarre/Kapelle: https://www.wikidata.org/wiki/Q1566786
- Wülfrath-Oberdüssel -> Gemarkung: https://www.wikidata.org/wiki/Q2123445

#### Kein Wikidata-Eintrag

- Ennepetal-Milspe
- Gladbeck-Butendorf
- "Sevelen <Issum>" und "Issum-Sevelen" (Issum ist vorhanden: https://www.wikidata.org/wiki/Q243337)
- Sennelager-Thune (Sennelager gibt es: https://www.wikidata.org/wiki/Q883649)
- Mönchengladbach-Hermges
- Heid <Wenden, Olpe>
- Hagen-Nahmer
- "Arrode <Werther, Westfalen>" bzw. "Werther-Arrode"
- Kirchlinde <Arnsberg>
- Heiligenhaus-Hofermühle
- Remscheid-Bliedinghausen
- Köln-Hohenlind
- Feldhausen <Westfalen>
- Ahle <Heek>
- Spork <Bocholt, Borken, Borken>
- Rahm <Kerken>
- Müssingen <Everswinkel>
- Mönchengladbach-Geistenbeck
- Hagen-Halden
- Gerlingen <Wenden, Olpe>
- Esbeck <Lippstadt>
- Barendorf <Iserlohn>
- Anröchte-Klieve
- Wunderthausen-Diedenshausen <Berleburg> (Für Wunderthausen und Diedenshausen existieren separate Einträge)
- Stockum <Coesfeld>
- Soest-Ardey
- Recklinghausen-Hillen
- Münster-Gittrup
- Köln-Severinsviertel
- Herscheid-Kiesbert
- Hagen-Oege

#### Historische Einheit aus Preußen

- (Land)kreis Solingen -> https://www.wikidata.org/wiki/Q1803464
- Kreis Hamm <Westfalen> -> https://www.wikidata.org/wiki/Q1604680
- (Land)kreis Düsseldorf -> https://www.wikidata.org/wiki/Q1803134

#### ?
- Kamp <Düsseldorf>
- Hamm-Nord -> vielleicht "Hamm-Norden" (https://www.wikidata.org/wiki/Q19687910)?
- Hagen-Kabel
- Bonn- Bad Honnef
- Grevenbroich-Welchenberg (ist Berg, Pfarrei, Kloster, Kinderheim...)
