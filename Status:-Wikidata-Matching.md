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

Status: umgesetzt, siehe https://github.com/hbz/lobid-resources/issues/880

# Automatisches Matching

GSW der Notationen 35, 36, 96, 97, 99 werden automatisch gematcht. Das Verfahren ist [hier](https://github.com/hbz/nwbib/wiki/Wikidata-Matchingverfahren) beschrieben.

## Ergebnis

### Matching erfolgt

- **Stand 23.01.2019**: [300.535](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+_exists_%3Aspatial) von [301.697 Einträgen mit den Notationen 99, 97, 96,36, 35 und einem GSW](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29) sind gematcht. Das sind 99,6%.
- **Stand 17.07.2018**: [294.063](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+_exists_%3Aspatial) von [296.176 Einträgen mit den Notationen 99, 97, 96,36, 35 und einem GSW](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29) sind gematcht. Das sind 99,29%.
- **Stand 06.09.2018**: [296.023](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+_exists_%3Aspatial) von [297.691 Einträgen mit den Notationen 99, 97, 96,36, 35 und einem GSW](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29) sind gematcht. Das sind 99,43%.
- **Stand 17.09.2018**: [297.679](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+_exists_%3Aspatial) von [297.920 Einträgen mit den Notationen 99, 97, 96,36, 35 und einem GSW](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29) sind gematcht. Das sind 99,92%.
- **Stand 02.10.2018**: [298.180](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+_exists_%3Aspatial) von [298.284 Einträgen mit den Notationen 99, 97, 96,36, 35 und einem GSW](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29) sind gematcht. Das sind 99,97%.
   - Zusätzlich: [6570](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3Acoverage+AND+NOT+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+_exists_%3Aspatial) von [8117](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3Acoverage+AND+NOT+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29) Einträgen mit anderen Notationen und GSW haben ein Matching zu Wikdata
- **Stand 09.10.2018**: [298.252](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+_exists_%3Aspatial) von [298.381 Einträgen mit den Notationen 99, 97, 96,36, 35 und einem GSW](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29) sind gematcht. Das sind 99,96%.
   - Zusätzlich: [7287](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3Acoverage+AND+NOT+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+_exists_%3Aspatial) von [8118](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3Acoverage+AND+NOT+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29) Einträgen mit anderen Notationen und GSW haben ein Matching zu Wikdata

### Kein Matching erfolgt

- **Stand 23.01.2019**: [1162 Titel ohne Wikidata-Match](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+NOT+_exists_%3Aspatial), [Liste der nicht gematchten 23 GSW](https://gist.github.com/acka47/94227c2a13c7e284a9c2d07700e364d3)
- **Stand 17.07.2018**: [2106 Titel ohne Wikidata-Match](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+NOT+_exists_%3Aspatial), [Liste der nicht gematchten 649 GSW](https://gist.github.com/acka47/94227c2a13c7e284a9c2d07700e364d3/9ea4fbe9be90fff5e7e489eeb96e5b60fbd9445d) (378 kommen nur einmal in der NWBib vor)
- **Stand 06.09.2018**: [1668 Titel ohne Wikidata-Match](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+NOT+_exists_%3Aspatial), [Liste der nicht gematchten 240 GSW](https://gist.github.com/acka47/94227c2a13c7e284a9c2d07700e364d3/9b1cdaca58ddc9da7852ba8ae2f4cd459db91b88) (142 kommen nur einmal in der NWBib vor)
- **Stand 17.09.2018**: [241 Titel ohne Wikidata-Match](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+NOT+_exists_%3Aspatial), [Liste der nicht gematchten 79 GSW](https://gist.github.com/acka47/94227c2a13c7e284a9c2d07700e364d3/088f2705d1692763cc070eaf975ecb757f58c285) (47 kommen nur einmal in der NWBib vor)
- **Stand 02.10.2018**: [129 Titel ohne Wikidata-Match](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+NOT+_exists_%3Aspatial), [Liste der nicht gematchten 16 GSW](https://gist.github.com/acka47/94227c2a13c7e284a9c2d07700e364d3/44e5a85069f5b2eabadec4913683c03b873d0550)
  - Sonstige Notationen: [1547 Titel ohne Wikidata Match](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3Acoverage+AND+NOT+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+NOT+_exists_%3Aspatial), [Liste der nicht gematchten 35 GSW](https://gist.github.com/acka47/d1719fb2329853ef8e02d284aa2f430d/9d6790a880b50547945473d4bff508b1afcfe4fc) (davon 21 der Notation 37, wo sich ein Matching eventuell gar nicht lohnt)
- **Stand 09.10.2018**: [104 Titel ohne Wikidata-Match](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+NOT+_exists_%3Aspatial), [Liste der nicht gematchten 14 GSW](https://gist.github.com/acka47/94227c2a13c7e284a9c2d07700e364d3/d00b59f3250d16db8f5c67f44df3ee774ad70539)
  - Sonstige Notationen: [831 Titel ohne Wikidata Match](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3Acoverage+AND+NOT+coverage%3A%2899+OR+97+OR+96+OR+37+OR+36+OR+35%29+AND+NOT+_exists_%3Aspatial), [Liste der nicht gematchten 10 GSW](https://gist.github.com/acka47/d1719fb2329853ef8e02d284aa2f430d/9245796876c86e4e3a19f6bbd603b158922a95b1)

## Qualität des erfolgten Matchings

Wir gehen davon aus, dass der allergrößte Teil der Matchings korrekt ist. Ab einem Matching Score von weniger als 35 Punkten finden sich allerdings zweifelhafte Matchings, so dass hier auch einmal geschaut werden muss und evtl. Anpassungen an Wikidata und/oder den Aleph-Daten vorgenommen werden müssen. Hier sind die 25 (Stand 2018-10-02) Strings mit einem Score von weniger als 35 Punkten  ([Quelle](http://stats.lobid.org/scoreCoverageCsv_alleWerte.csv)):

```csv
17 Heddinghausen  Preußisch Oldendorf|99 ,26.855623,Q798710
 3 Petershagen Gernheim|99 ,24.489777,Q2042265
 2 Klein Vernich|99 ,24.148233,Q1319918
 3 Herne Holsterhausen|99 ,23.69178,Q834265
 8 Holsterhausen  Herne|99 ,23.69178,Q834265
35 Förde  Lennestadt|99 ,22.672707,Q1546105
31 Burbach  Siegen Wittgenstein|99 ,22.481035,Q1625527
 2 Senne II|99 ,22.469162,Q2271193
 6 Ober Rödinghausen|99 ,22.012714,Q1661576
 1 Kreuztal Langenau|99 ,21.8439,Q1017351
 2 Langenau  Kreuztal|99 ,21.8439,Q1017351
72 Altena  Westf|99 ,20.008686,Q1157435
 1 Nordhagen|99 ,19.314178,Q257474
 1 Sudhagen|99 ,19.314178,Q257474
12 Gernheim|99 ,18.353443,Q2042265
 1 Liemke|99 ,18.353443,Q2244792
 2 Kleusheim|99 ,18.24863,Q437316
 3 Velpe|99 ,18.24863,Q2512628
 7 Bielefeld Gadderbaum|99 ,17.531101,Q23559794
 2 Eßhoff|99 ,15.024708,Q1368836
 9 Großburlo|99 ,11.652989,Q23835486
 1 Behringhausen|99 ,11.643241,Q151243
11 Hasslinghausen|99 ,11.643241,Q1592134
 7 Kirchende|99 ,9.887161,Q1506575
11 Gadderbaum|99 ,8.527262,Q23559794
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