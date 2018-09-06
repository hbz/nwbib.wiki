# Inhalt

- [Kurze Handreichung zur Suche nach GSW und Wikidata-Links in lobid-resources](#kurze-handreichung-zur-suche-nach-gsw-und-wikidata-links-in-lobid-resources)
  * [Suche nach Titeln mit einem bestimmten GSW](#suche-nach-titeln-mit-einem-bestimmten-gsw)
  * [Ansicht des verlinkten Wikidata-Eintrags](#ansicht-des-verlinkten-wikidata-eintrags)
  * [Suche nach Titeln mit fehlender Wikidata-Verlinkung](#suche-nach-titeln-mit-fehlender-wikidata-verlinkung)
- [Übersicht: Textstrings nach Notation](#%C3%9Cbersicht-textstrings-nach-notation)
- [Kein Matching](#kein-matching)
- [Manuelles Matching](#manuelles-matching)
- [Automatisches Matching](#automatisches-matching)
  * [Ergebnis](#ergebnis)
    + [Matching erfolgt](#matching-erfolgt)
    + [Kein Matching erfolgt](#kein-matching-erfolgt)
  * [Qualität des erfolgten Matchings](#qualit%C3%A4t-des-erfolgten-matchings)
    + [Fehlerursachen](#fehlerursachen)
      - [Stadtbezirke](#stadtbezirke)
      - [Klöster](#kl%C3%B6ster)
      - [Burgen & Schlösser](#burgen--schl%C3%B6sser)
      - [Bauernschaften](#bauernschaften)
      - [Wohnplätze etc.](#wohnpl%C3%A4tze-etc)
      - [Kein Wikidata-Eintrag](#kein-wikidata-eintrag)
      - [Inkorrekte Notationen](#inkorrekte-notationen)
      - [Sonstige Nicht-Matches](#sonstige-nicht-matches)
- [Weiteres Vorgehen](#weiteres-vorgehen)
  * [Ziel](#ziel)
  * [Offene Fragen](#offene-fragen)
  * [Verfahrensvorschlag](#verfahrensvorschlag)

# Kurze Handreichung zur Suche nach GSW und Wikidata-Links in lobid-resources

Zunächst sollen hier kurz die notwendigen Kenntnisse vermittelt werden, um selbst ein wenig die der NWBib zugrundeliegenden lobid-Daten abfragen und untersuchen zu können. Zur eigenständigen Analyse kann einfach die jeweilige Suchanfrage im lobid-resources-Suchfeld unter [https://lobid.org/resources](https://lobid.org/resources) eingegeben werden.

## Suche nach Titeln mit einem bestimmten GSW

GSW stehen im Feld `coverage` zusammen mit der Notation, zu der sie vergeben wurden. Siehe z. B. das JSON des Titels [HT016002058](https://lobid.org/resources/HT016002058.json) (zur besseren Ansicht von JSON im Browser empfiehlt sich die Installation einer Browser Extension wie [JSONView](https://addons.mozilla.org/de/firefox/addon/jsonview/) für Firefox oder [JSON Formatter](https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa) für Chrome):

```json
{
  "id":"http://lobid.org/resources/HT016002058#!",
  "coverage":[
    "Graefenthal <Goch> | 99"
  ]
}
```
Die Suche nach allen Titeln mit einem bestimmten GSW sollte somit über das Feld `coverage` mit einer Phrasensuche erfolgen, z.B. [`coverage:"Graefenthal <Goch>"`](https://lobid.org/resources/search?q=coverage:"Graefenthal+<Goch>").

## Ansicht des verlinkten Wikidata-Eintrags

Momentan zeigen wir die Wikidata-Verlinkung nicht im HTML an, so dass dafür im JSON nachgeschaut werden muss, und zwar unter dem Feld `spatial`, wo man im Feld 'label' die Vorzugsbezeichnung und unter `id` die URI des Wikidata-Eintrags findet. Siehe z.B. [HT017710082](https://lobid.org/resources/HT017710082.json):

```json
{
  "id":"http://lobid.org/resources/HT017710082#!",
  "spatial":[
    {
      "id":"http://www.wikidata.org/entity/Q6916",
      "label":"Herzogenrath",
      "geo":{
        "lat":50.866666666667,
        "lon":6.1
      },
      "type":[
        "http://www.wikidata.org/entity/Q54935786",
        "http://www.wikidata.org/entity/Q262166"
      ]
    }
  ]
}
```

-----

**Anmerkung:** lobid-resources beinhaltet die ganzen hbz-Verbunddaten. Allerdings finden sich die Informationen zu GSW und verlinkten Orten in Wikidata (i.e. die Felder `coverage` und `spatial`) nur bei NWBib-Titeln , so dass eine entsprechende Anfrage nicht explizit auf das NWBib-Set eingeschränkt werden muss. Falls für andere Anfragen eine solche Einschränkung nötig ist, sieht diese wie folgt aus: [`inCollection.id:"http://lobid.org/resources/HT014176012#!"`](https://lobid.org/resources/search?q=inCollection.id%3A%22https://lobid.org/resources/search?q=inCollection.id:%22http://lobid.org/resources/HT014176012#!%22). Zum vertieften Verständnis der Abfragemöglichkeiten von JSON-Daten in Elasticsearch siehe auch den Beitrag zu lobid-gnd ["Formulierung komplexer Suchanfragen"](http://blog.lobid.org/2018/07/06/lobid-gnd-queries.html).

-----

## Suche nach Titeln mit fehlender Wikidata-Verlinkung

Es lassen sich recht komplexe Anfragen mit lobid-resources generieren, z.B. nach allen Titel in der NWBib  mit GSW zu den Notationen 35, 36,96, 97 oder 99 aber ohne Wikidata-Verlinkung. Hier kommt uns die `_exists_`-Abfrage zur Hilfe:
[`inCollection.id:"http://lobid.org/resources/HT014176012#!" AND coverage:(99 OR 97 OR 96 OR 36 OR 35) AND NOT _exists_:spatial`](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+NOT+_exists_%3Aspatial)

# Übersicht: Textstrings nach Notation

Die folgende Übersicht beinhaltet alle Notationen, bei denen zusätzlich auch "gliedernde Schlagwörter" (GSW) vergeben werden. Sie gibt folgende Informationen (Stand: März 2018):

- wie viele Titel sind mit der jeweiligen Notation versehen ("Titel mit Notation")
- wieviele Titel die Notation *und* ein GSW besitzen ("Titel mit zusätzlichen GSW")
- welche distinkten Strings als GSW vergeben sind ("enthaltene Textstrings").
- ob die GSW automatisch ("a") oder manuell ("m") oder gar nicht ("n") auf Wikidata-Entitäten gematcht werden.

Die Informationen sind jeweils mit Links zu den jeweiligen Titeln bzw. einer Liste der GSW versehen.

| Notation | Content | Titel mit Notation | Titel mit zusätzlichen GSW | enthaltene Textstrings | a/m/n |
|---|---|---|---|---|---|
| 99 | Städte, kreisfreie Städte, Gemeinden, Ortsteile plus teilweise Stadtbezirke und leider auch andere wie z.B. Klöster etc. | 276139 | [276139](http://lobid.org/resources/search?q=coverage%3A%22%7C+99%22) | [hier](https://gist.github.com/acka47/90f6a0022ff8b22deafa4b19235f7d76) | a |
| 97 | Kreise | [14368](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n97) | [14429](http://lobid.org/resources/search?q=coverage%3A%22%7C+97%22) | [hier](https://gist.github.com/acka47/d44ab5c19cf5ccb9c2f87ef2c0dfeee2) | a |
| 96 | Regierungsbezirke | [1562](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n96) | [1565](http://lobid.org/resources/search?q=coverage%3A%22%7C+96%22) | [hier](https://gist.github.com/acka47/8493783d025d75b4beba31532c39ae90) | a |
| 74 | Kleinere weltliche Territorien in Westfalen | [534](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n74) | [515](http://lobid.org/resources/search?q=coverage%3A%22%7C+74%22) | [hier](https://gist.github.com/acka47/420047c8be3bc4979d9dffa814bcbb03) | [m](https://github.com/hbz/lobid-resources/issues/764#issuecomment-381528068) |
| 72 | Kleinere geistliche Territorien in Westfalen | [41](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n72) | [39](http://lobid.org/resources/search?q=coverage%3A%22%7C+72%22) | "Hochstift Corvey" (38), "Höxter" (8), "Corvey" (2), "Herford (Reichsstift)" (1) | [m](https://github.com/hbz/lobid-resources/issues/764#issuecomment-373405405) |
| 54 | Kleinere weltliche Territorien im Rheinland | [130](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n54) | [109](http://lobid.org/resources/search?q=coverage%3A%22%7C+54%22) | [hier](https://gist.github.com/acka47/0095130ea965611cd0b3615e040b24e1) | m |
| 52 | Kleinere geistliche Territorien im Rheinland | [51](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n52) | [37](http://lobid.org/resources/search?q=coverage%3A%22%7C+52%22) | "Stift Essen" (26), "Kloster Werden" (6), "Reichsabtei Kornelimünster" (4), "Reichsabtei Burtscheid" (2) | [m](https://github.com/hbz/lobid-resources/issues/764#issuecomment-373404272) | 
| 37 | Katholische Kirche. Dekanate | [28](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n37) | [28](http://lobid.org/resources/search?q=coverage%3A%22%7C+37%22) | [hier](https://gist.github.com/acka47/e6c48e13c526b9a9fab8b7e014e69941) | n |
| 36 | Katholische Kirche. Diözesen | [1993](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n36) | [1969](http://lobid.org/resources/search?q=coverage%3A%22%7C+36%22) | [hier](https://gist.github.com/acka47/10527df0357eafd9eee99d075186c57e) | a |
| 35 | Evangelische Kirche. Kirchenkreise | [212](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n35) | [200](http://lobid.org/resources/search?q=coverage%3A%22%7C+35%22) | [hier](https://gist.github.com/acka47/86552f99092a2900a6137a2a58cedb08) | [a](https://github.com/hbz/lobid-resources/issues/764#issuecomment-373400938) |
| 28 | Eifel | [2715](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n28) | [688](http://lobid.org/resources/search?q=coverage%3A%22%7C+28%22) |"Nordeifel" (389), "Hohes Venn" (130), "Monschauer Land" (76), "Rureifel" (52), "Kalkeifel (33), "Mechernicher Voreifel" (13), "Kalterherberg" (1), Eifel" (1) | [m](https://github.com/hbz/lobid-resources/issues/764#issuecomment-373403493) |
| 24 | Niederrhein-Gebiet | [6333](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n24) | [1259](http://lobid.org/resources/search?q=coverage%3A%22%7C+24%22) | [hier](https://gist.github.com/acka47/457bfea37a445f9fdbac28a314aa92e6)| ? |
| 14 | Sauerland | [3173](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n14) | [512](http://lobid.org/resources/search?q=coverage%3A%22%7C+14%22) | [hier](https://gist.github.com/acka47/1c1cce195b9a136bd835a32a49747ffa) | n |
| 12 | Weserbergland | [1850](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n12) | [1469](http://lobid.org/resources/search?q=coverage%3A%22%7C+12%22) | [hier](https://gist.github.com/acka47/44c3dadf6279540cccfa5c63065ab3fc) | ? |
| 10 | Westfälische Bucht | [4521](https://nwbib.de/search?nwbibspatial=http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%23n10) | [4313](http://lobid.org/resources/search?q=coverage%3A%22%7C+10%22) | [hier](https://gist.github.com/acka47/d76c0f043cb287f7c37e580dd85e3cac) | n |

# Kein Matching

Für die Notationen 10, 14, 37 scheint ein Matching nicht sinnvoll, weil entweder überhaupt zu wenige GSW mit der Notation vergeben wurden (37) oder es sich um Einheiten handelt, die teilweise nicht in Wikidata auftauchen.

# Manuelles Matching

Bei einigen Notationen (28, 52, 54, 72, 74) werden nur wenige unterschiedliche Textstrings bei den GSW verwendet, so dass ein manuelles Matching sinnvoll ist. Das Matching wurde auch teilweise bereits vorbereitet, siehe https://github.com/hbz/lobid-resources/issues/764#issuecomment-373403493 ff.

Status: noch nicht umgesetzt, https://github.com/hbz/lobid-resources/issues/880

# Automatisches Matching

GSW der Notationen 35, 36, 96, 97, 99 werden automatisch gematcht. Das Verfahren ist [hier](https://github.com/hbz/nwbib/wiki/Wikidata-Matchingverfahren) beschrieben.

## Ergebnis

### Matching erfolgt

- **Stand 17.07.2018**: [294.063](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+_exists_%3Aspatial) von [296.176 Einträgen mit den Notationen 99, 97, 96,36, 35 und einem GSW](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29) sind gematcht. Das sind 99,29%.
- **Stand 06.09.2018**: [296.023](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+_exists_%3Aspatial) von [297.691 Einträgen mit den Notationen 99, 97, 96,36, 35 und einem GSW](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29) sind gematcht. Das sind 99,43%.

### Kein Matching erfolgt

- **Stand 17.07.2018**: [2106 Titel ohne Wikidata-Match](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+NOT+_exists_%3Aspatial), [Liste der nicht gematchten 649 GSW](https://gist.github.com/acka47/94227c2a13c7e284a9c2d07700e364d3/9ea4fbe9be90fff5e7e489eeb96e5b60fbd9445d) (378 kommen nur einmal in der NWBib vor)
- **Stand 06.09.2018**: [1668 Titel ohne Wikidata-Match](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+NOT+_exists_%3Aspatial), [Liste der nicht gematchten 240 GSW](https://gist.github.com/acka47/94227c2a13c7e284a9c2d07700e364d3/9b1cdaca58ddc9da7852ba8ae2f4cd459db91b88) (142 kommen nur einmal in der NWBib vor)

## Qualität des erfolgten Matchings

Wir gehen davon aus, dass der allergrößte Teil der Matchings korrekt ist. Ab einem Matching Score von weniger als 35 Punkten finden sich allerdings zweifelhafte Matchings, so dass hier auch einmal geschaut werden muss und evtl. Anpassungen an Wikidata und/oder den Aleph-Daten vorgenommen werden müssen. Hier sind die etwa 80 Strings mit einem Score von weniger als 35 Punkten:

```csv
771 Bergisch Gladbach |99 , 34,164047, Q15122735
  5 Düsseldorf  Nord |99 , 33,733803, Q1428808
  1 Velbert Hardenberg |99 , 32,441048, Q1982226
  1 Detmold Leistrup Meiersfeld |99 , 32,07806, Q48223
  4 Weilerswist Klein Vernich |99 , 30,142883, Q1319918
  1 Delbrück Nordhagen |99 , 27,484509, Q257474
  1 Delbrück Sudhagen |99 , 27,484509, Q257474
  5 Leistrup Meiersfeld |99 , 26,69437, Q48223
 24 Bockum  Düsseldorf |99 , 26,543655, Q881495
  3 Düsseldorf Bockum |99 , 26,543655, Q881495
  8 Düsseldorf Einbrungen |99 , 26,543655, Q881495
  2 Düsseldorf Froschenteich |99 , 26,543655, Q881495
  1 Einbrungen  Düsseldorf |99 , 26,543655, Q881495
  6 Ober Rödinghausen |99 , 25,673645, Q1661576
 17 Heddinghausen  Preußisch Oldendorf |99 , 25,5256, Q798710
280 Steinfurt  Westfalen |99 , 25,492546, Q181609
 25 Montjoie |99 , 25,342813, Q200783
  1 Ondrup  Lüdinghausen |99 , 24,977175, Q2271723
  2 Rhein Erft Kreis |99 , 24,588448, Q3989
  3 Petershagen Gernheim |99 , 24,039804, Q2042265
  1 Detmold Herberhausen |99 , 23,28509, Q48220
  1 Herberhausen  Detmold |99 , 23,28509, Q48220
  3 Herne Holsterhausen |99 , 23,256395, Q834265
  8 Holsterhausen  Herne |99 , 23,256395, Q834265
  8 Klein Vernich |99 , 23,220512, Q1319918
  1 Olpe Kleusheim |99 , 22,949862, Q437316
 34 Förde  Lennestadt |99 , 21,67431, Q1546105
  1 Lennestadt Förde |99 , 21,67431, Q1546105
  2 Senne II |99 , 21,467812, Q2271193
  3 Aachen Frankenberg |99 , 21,004444, Q1390913
  1 Kreuztal Langenau |99 , 20,9477, Q1017351
  2 Langenau  Kreuztal |99 , 20,9477, Q1017351
  1 Erkrath Millrath |99 , 20,929972, Q1355151
  1 Rödinghausen  Menden  Sauerland |99 , 20,821392, Q1661576
  2 Städteregion Aachen |99 , 20,332764, Q200836
  1 Hückelhoven Doverhahn |99 , 20,177773, Q1252946
 18 Einbrungen |99 , 19,63593, Q881495
 19 Weilerswist Vernich |99 , 19,504852, Q1319918
  1 Märkischer Kreis |99 , 19,11341, Q5839
  1 Essen Königssteele |99 , 18,614534, Q1368652
  1 Nordhagen |99 , 18,560091, Q257474
  1 Sudhagen |99 , 18,560091, Q257474
  1 Wehrendorf  Vlotho |99 , 18,37153, Q2508050
 72 Remscheid Lennep |99 , 18,113216, Q18923118
 85 Bonn Beuel |99 , 17,926395, Q2130101
 12 Gernheim |99 , 17,92141, Q2042265
  1 Liemke |99 , 17,92141, Q2244792
  2 Kleusheim |99 , 17,795502, Q437316
  3 Velpe |99 , 17,795502, Q2512628
  7 Bonn Hardtberg |99 , 17,557528, Q153774
  3 Menden Rödinghausen |99 , 17,451036, Q1661576
108 Bonn  Bad Godesberg |99 , 17,26836, Q1279445
 20 Bonn Bad Godesberg |99 , 17,26836, Q1279445
 11 Oestrum  Duisburg |99 , 17,22264, Q819743
  7 Bielefeld Gadderbaum |99 , 17,137732, Q23559794
  1 Wilnsdorf Unterwilden |99 , 17,00618, Q2570532
  1 Bottenbach  Kreuztal |99 , 17,005627, Q1017351
  1 Kreuztal Bottenbach |99 , 17,005627, Q1017351
106 Langenberg  Velbert |99 , 14,935134, Q2407574
  1 Langenberg Velbert |99 , 14,935134, Q2407574
  2 Velbert  Langenberg |99 , 14,935134, Q2407574
 24 Velbert Langenberg |99 , 14,935134, Q2407574
206 Bonn Godesberg |99 , 14,648233, Q1279445
  2 Eßhoff |99 , 14,501928, Q1368836
  1 Klafeld |99 , 14,2913265, Q1499068
  1 Böckenförde |99 , 13,46149, Q1019826
 50 Lennep |99 , 13,46149, Q18923118
  9 Großburlo |99 , 11,198996, Q23835486
  2 Solterwisch |99 , 11,198996, Q832070
  1 Behringhausen |99 , 11,050992, Q151243
 11 Hasslinghausen |99 , 11,050992, Q1592134
  4 Trompet |99 , 11,020503, Q819743
  1 Untergrüne |99 , 11,020503, Q1551893
  1 Unterwilden |99 , 9,734405, Q2570532
  2 Solingen Unterburg |99 , 9,714318, Q1014705
  7 Kirchende |99 , 9,40866, Q1506575
 11 Gadderbaum |99 , 8,465681, Q23559794
  2 Vaals |99 , 8,270525, Q325180
  2 Steinbründorf |99 , 7,967799, Q2508050
  1 Wehrendorf |99 , 7,967799, Q2508050
  1 Gielgen |99 , 7,9664264, Q317334
```


### Fehlerursachen

Die Ursache von Nicht- oder Fehl-Matchings ist zumeist, dass die entsprechende Einheit nicht (mehr) eine von den administrativen Einheiten ist, die für das Matching von Wikidata geholt werden (Regierungsbezirk, Landkreis (auch preußisch), kreisfreie Stadt, Gemeinde, Ortsteil, Stadtteil von Düsseldorf oder Köln) oder dass es schlicht keinen entsprechenden Wikidata-Eintrag gibt. Im folgenden einige Beispiele:

#### Stadtbezirke

Teilweise sind als GSW zu Notation "99" Namen von jetzigen Stadtbezirken eingetragen, die aber nicht Teil des Matching-Indexes sind. Folglich kommt es zu Nicht- oder Fehl-Matchings. "Dortmund-Nord" wird etwa gar nicht gematcht und es gibt folgende Fehl-Matchings:

- Stadtbezirke von Wuppertal
   - Vohwinkel (Stadtbezirk von Wuppertal) wird derzeit gematcht auf http://www.wikidata.org/entity/Q15110959
   - Wuppertal-Ronsdorf, derzeit http://www.wikidata.org/entity/Q15111937
   - Wuppertal-Cronenberg, derzeit http://www.wikidata.org/entity/Q1140913
   - ...
- Remscheid-Lennep -> http://www.wikidata.org/entity/Q18923118
- Stadtbezirke von Bonn
   - Bonn-Beuel
   - Bonn-Bad Godesberg
   - ...
- Stadtbezirke von Bonn
   - Bonn-Beuel, derzeit http://www.wikidata.org/entity/Q2130101
   - Bonn-Bad Godesberg, derzeit http://www.wikidata.org/entity/Q1279445
   - ...
- Stadtbezirke von Velbert (außer Neviges)

#### Klöster

Teilweise stehen als GSW zu "99" Namen von Klöstern, die ebenfalls nicht im Matching-Index sind.

- "Graefenthal <Goch>" und "Goch-Gräfenthal"
- Rees-Schledenhorst
- Rees-Schledenhorst fälschlicherweise auf https://www.wikidata.org/wiki/Q1775996 gematcht

#### Burgen & Schlösser

Teilweise stehen als GSW zu "99" Namen von Burgen oder Schlössern, die ebenfalls nicht im Matching-Index sind. Beispiele:

- "Aspel, Rees" derzeit nicht gematcht, siehe auch https://de.wikipedia.org/wiki/Haus_Aspel
- "Reuschenberg <Elsdorf, Erftkreis>", derzeit nicht gematcht, siehe auch https://www.wikidata.org/wiki/Q15790363

#### Bauernschaften

- Ostendorf <Horstmar> -> https://www.wikidata.org/wiki/Q20181706
- Gescher-Estern -> https://www.wikidata.org/wiki/Q43161686
- Höven <Rosendahl, Coesfeld> -> https://www.wikidata.org/wiki/Q1579537

#### Wohnplätze etc.

- "Erkrath-Neandertal", derzeit nicht gematcht, siehe https://www.wikidata.org/wiki/Q47012158
- - Köln-Severinsviertel

#### Kein Wikidata-Eintrag

Manche Ortsteile sind noch nicht in Wikdata verzeichnet.

- "Sevelen <Issum>" und "Issum-Sevelen" (Issum ist vorhanden: https://www.wikidata.org/wiki/Q243337)
- Sennelager-Thune (Sennelager gibt es: https://www.wikidata.org/wiki/Q883649)
- Mönchengladbach-Hermges
- Hagen-Nahmer
- "Arrode <Werther, Westfalen>" bzw. "Werther-Arrode"
- Kirchlinde <Arnsberg>
- Heiligenhaus-Hofermühle
- Remscheid-Bliedinghausen
- Köln-Hohenlind
- Rahm <Kerken>
- Mönchengladbach-Geistenbeck
- Hagen-Halden
- Gerlingen <Wenden, Olpe>
- Esbeck <Lippstadt>
- Barendorf <Iserlohn>
- Anröchte-Klieve
- Herscheid-Kiesbert
- Hagen-Oege

#### Inkorrekte Notationen

Einige Fehlmatchings entstehen auch durch inkorrekte Notationen in den Aleph-Daten. Da wir Kreise auf Kreise matchen, gibt es Fehler bei Eintragungen eines Kreises mit einer anderen Notation als `97`. Hier eine Liste dieser Fälle (Quelle ist [http://stats.lobid.org/scoreCoverageCsv_alleWerte.csv](http://stats.lobid.org/scoreCoverageCsv_alleWerte.csv)):

- "Rhein Erft Kreis |99" ist gematcht mit [Q3989](http://www.wikidata.org/entity/Q3989) (Bergheim) anstatt [Q6292](http://www.wikidata.org/entity/Q6292) (Rhein-Erft-Kreis)
- "Mettmann  Kreis |99" ist gematcht mit [Q14878](http://www.wikidata.org/entity/Q14878) (Mettmann) anstatt [Q6257](http://www.wikidata.org/entity/Q6257) (Kreis Mettman)
- "Kreis Wesel |99" gematcht auf [Q4011](http://www.wikidata.org/entity/Q4011) anstatt [Q6245](http://www.wikidata.org/entity/Q6245)
- "Kreis Viersen |99 " und "Viersen  Kreis |99" ist gematcht mit [Q3902](http://www.wikidata.org/entity/Q3902) anstatt [Q6249](http://www.wikidata.org/entity/Q6249)
- Weitere Kreise in Notation 99: "Kleve  Kreis |99" , "Kreis Kleve |99 ", "Kreis Heinsberg |99 ", "Rhein Kreis Neuss |99 ", "Ennepe Ruhr Kreis |99 ", " Rhein Sieg Kreis |99 ", "Märkischer Kreis |99 "

#### Sonstige Nicht-Matches

- "Engelskirchen-Braunswerth" -> Villa, siehe https://www.wikidata.org/wiki/Q15852896
- Köln-Michaelshoven -> Diakonie, siehe https://www.wikidata.org/wiki/Q1208265
- Wuppertal-Burgholz ->  Wald, siehe https://www.wikidata.org/wiki/Q1355524
- Viersen-Johannistal -> Klinik: https://de.wikipedia.org/wiki/Heil-_und_Pflegeanstalt_S%C3%BCchteln-Johannistal_%E2%80%93_Abteilung_Waldniel
- Solingen-Rupelrath -> Pfarre/Kapelle: https://www.wikidata.org/wiki/Q1566786
- Wülfrath-Oberdüssel -> Gemarkung: https://www.wikidata.org/wiki/Q2123445
- Kamp <Düsseldorf>
- Hamm-Nord -> vielleicht "Hamm-Norden" (https://www.wikidata.org/wiki/Q19687910)?
- Hagen-Kabel
- Bonn- Bad Honnef
- Grevenbroich-Welchenberg (ist Berg, Pfarrei, Kloster, Kinderheim...)

# Weiteres Vorgehen

## Ziel

Bevor Möglichkeiten für das weitere Vorgehen genannt werden, sollen zunächst noch einmal die Ziele genannt werden. Laut dem [Konzept](https://github.com/hbz/nwbib/wiki/Neukonzeption-der-Raumsystematik#ziele) gibt es folgende Ziele:

> - hierarchische Darstellung der Raumnotationen nach Regierungsbezirken, Kreisen, Orten und Ortsteilen (entsprechend der Verwaltungsstruktur in NRW)
> - keine Mehrfacheintragungen und Zusammenführung von Titeln zu einem Ortsteil vor und nach der Eingemeindung 

Konkret bedeutet dies als Endergebnis:

1. In Aleph werden keine Textstrings mehr verwendet, sondern ausschließlich NWBib-Notationen sowie QIDs (=Wikidata-IDs).
2. Auf Basis der vorhandenen IDs wird eine hierarchische Repräsentation der Systematik angeboten ([Prototyp für die Notationen 96, 97, 99](https://test.nwbib.de/classification?t=Wikidata))

Für das Erreichen des Ziels müssen technisch folgende Dinge umgesetzt werden:

1. Alle GSW müssen in Aleph durch QIDs ersetzt oder gelöscht werden.
2. Ein Verfahren zur leichten Übernahme von QIDs für die Katalogisierung muss existieren (siehe https://github.com/hbz/nwbib/issues/399)

## Offene Fragen

Bisher ging es in der Diskussion meist nur um GSW der Notationen 96, 97, 99. Es muss geklärt werden, wie mit GSW - anderer Notationen umgegangen werden soll.

## Verfahrensvorschlag

Es sollten möglichst alle GSW durch QIDs ersetzt werden, um das Projekt abzuschließen und nicht noch länger hinzuziehen. Folgende Aufgaben müssten erledigt werden:

1. *NWBib-Redaktion*: Entscheidung zum Umgang mit GSW aus anderen Notationen als 96, 97, 99. Wenn Matching erwünscht, dann Kontrolle der Vorschläge zum manuellen Matching unter https://github.com/hbz/lobid-resources/issues/764#issuecomment-373403493 ff.
2. *hbz*: Umsetzen des manuellen Matchings
3. *NWBib-Redaktion*: Um Nicht- und Falsch-Matchings bei der automatisierten Variante wenn nicht auszuschließen, so doch zu minimieren, müssen neue Wikidata-Artikel angelegt sowie GSW in Aleph bereinigt/korrigiert werden. Frau Niemann und Frau Pflughaupt haben hier bereits einiges auf Wikidata (siehe [hier](https://www.wikidata.org/wiki/Special:Contributions/NWBib-Nie) und [hier](https://www.wikidata.org/wiki/Special:Contributions/Nwbibduesseldorf)) und in Aleph geleistet. Einige wichtige Punkte/Fragen:
    - Für [nicht-gematchte GSW](https://github.com/hbz/nwbib/wiki/Status:-Wikidata-Matching#kein-matching-erfolgt) müssen neue Wikidata-Einträge angelegt werden.
    - Bei Fehlern müssen u.U. GSW gelöscht oder Notationen geändert werden. Eine umfangreiche aber nicht umfassende Liste von Problemen ist im Abschnitt [Fehlerursachen](https://github.com/hbz/nwbib/wiki/Status:-Wikidata-Matching#fehlerursachen) zu finden. Die für Juli ausstehende Aktualisierung der Analyse der Matchingqualität wird weitere Baustellen offenbaren.
    - [Inkorrekte Notationen](#inkorrekte-notationen) sollten in Aleph korrigiert werden.
    - Da dies eine häufige Fehlerquelle ist, sollte diskutiert werden: Wie soll mit Namen von Stadtbezirken als GSW umgegangen werden?
    - Wie gesagt gibt es [378 GSW, die nicht auf einen Wikidata-Eintrag gematcht werden konnten und nur ein einziges Mal in der NWBib vorkommen](https://gist.github.com/acka47/94227c2a13c7e284a9c2d07700e364d3#file-not-matched-coverage-txt-L274-L651). Es sollte überlegt werden, ob diese der Einfachheit halber gelöscht werden bzw. durch andere GSW ersetzt werden, die häufiger vorkommen.
4. *hbz*: Um den Fortschritt zu dokumentieren und um zu erkennen, wann ein Umstieg bei der Katalogisierung stattfinden kann, sollten regelmäßig aktualisierte Statistiken zu Nicht- und Falschmatchings geliefert werden.