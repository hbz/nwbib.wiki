# Input der ULB Münster

_Die Kolleginnen und Kollegen der ULB Münster haben sich mit dem hier skizzierten Ansatz auseinandergesetzt und Anfang September 2017 ein Papier und einen erweiterten Gliederungsvorschlag zur geplanten Modernisierung der NWBib-Ortssystematik vorgelegt._

- [Erweiterung und Präsentation der Systematik der Nordrhein-Westfälischen
Bibliographie: klassifikatorische Probleme, Vorschläge, Anfragen](https://wiki1.hbz-nrw.de/download/attachments/312999940/20170906_NWBib-Systematik.Erweiterung_Pr%C3%A4sentation.pdf) (PDF)
- [Gliederungsvorschlag der ULB Münster für die erweiterte Systematik](https://wiki1.hbz-nrw.de/download/attachments/312999940/20170906_gliederungsvorschlag-ortssystematik.xlsx) (xslx)

# Ziele

- hierarchische Darstellung der Raumnotationen nach Regierungsbezirken, Kreisen, Orten und Ortsteilen (entsprechend der Verwaltungsstruktur in NRW)
- keine Mehrfacheintragungen und Zusammenführung von Titeln zu einem Ortsteil vor und nach der Eingemeindung


# Methode: Normdaten anstatt Freitext

Eine Lösung sollte die genannten Ziele erreichen und möglichst nachhaltig sein. Aus der Perspektive des hbz bietet sich der Einsatz von Normdaten an.

# Anforderungen

1. Abdeckung: Die Normdaten sollten alle Orte abdecken, die bis jetzt in der Ortsverschlagwortung genutzt wurden.
2. Die hierarchischen Beziehungen zwischen den Orten (z.B. Stadt -> Stadtteil) sollten flächendeckend enthalten sein.
3. Erweiterbarkeit: Die Normdaten sollten durch die NWBib-Redaktion korrigiert und erweitert werden können.

Die GND enthält kaum Hierarchien. Von [knapp 300.000 Geographika](http://test.lobid.org/authorities/search?q=*+AND+type:%22PlaceOrGeographicName%22) in der GND haben [etwa 12.5000](http://test.lobid.org/authorities/search?q=hierarchicalSuperiorOfPlaceOrGeographicName%3A*+AND+type%3A%22PlaceOrGeographicName%22) eine übergeordnete administrative Einheit angegeben. Aus diesem Grund wäre sie nur mit sehr großem Editierungsaufwand als alleinige Normdatei zur Generierung der Systematik nutzbar.

# Wikidata

Das lobid-Team favorisiert die Nutzung von Wikidata als Normdatei.

## Vorteile

- Im Gegensatz zur GND hat Wikidata eine gute Abdeckung von Ortshierarchien und eine einfache Möglichkeit fehlende Hierarchien zu ergänzen.
- Wikidata stellt eine kostenlose Infrastruktur zur Pflege und Versionierung der Nordmaten dar. Entwicklungskosten für eine mögliche NWBib-spezifische Lösung werden gespart.
- Wikidata enthält bereits eine Menge von Daten und Informationen, die im Kontext der NWBib genutzt werden können. Neben Namensformen, Hierarchien und Geokoordinaten sind dies z.B.:
   - Links zu Wappen und Bildern, die im Kontext der NWBib angezeigt werden könnten
   - Links zu Wikipedia-Artikeln mit Beschreibungstexten über die Orte, die innerhalb der NWBib genutzt werden könnten.
   - Sonstige Informationen wie Einwohnerzahl, Wappen etc.
- Wikidata ist offen editierbar durch alle Interessierten. Dadurch sind hohe Aktualität und schnelle Korrekturen gewährleistet.

## Nachteile

- In Wikidata fehlende Orte und Hierarchien müssten durch das lobid-Team und die NWbib-Redaktion (halb-)automatisch ergänzt werden.
- Wikidata ist offen editierbar durch alle Interessierten. Dies ermöglicht die Ergänzung inkorrekter Informationen durch Dritte und Vandalismus.

## Ein Workflow der Ortsverschlagwortung mit Wikidata

In diesem Abschnitt wird ein möglicher Workflow der NWBib-Ortsverschlagwortung mit Wikidata entworfen.

### Voraussetzungen

- Freitexte aus Feld 700n (Notationen 99, 97, 96, 74, 72, 54, 52, 37, 36, 35, 28, 24, 14, 12, 10) sind auf Wikidata gemappt und im Aleph-System durch Wikidata-IDs (auch "QID" genannt, weil alle mit einem "Q" beginnen) ausgetauscht worden.
- Ein graphisches User Interface zum Durchsuchen und Browsen der auf Wikidata basierenden NWBib-Ortshierarchie ist verfügbar. Eine regelmäßige Aktualisierung der Datenbasis (sprich: ein Export der in der NWBib genutzen Orte aus Wikidata) findet statt.

Frage: Soll die Ortssystematik alle NRW-Orte enthalten oder nur jene, mit denen NWBib-Titel verschlagwortet sind?

### Workflow Verschlagwortung

![wikidata-based workflow](https://app.syncwerk.de/f/30b3cfae61/?raw=1)

## Abdeckung: Orte und Hierarchien

- Derzeit sind gut 10.000 administrative Einheiten in NRW in Wikidata verzeichnet: http://tinyurl.com/y7mucqff). Darin sind auch Naturschutzgebiete und Wahlkreise enthalten, die im Kontext der NWBib (bisher) nicht für die Ortsverschlagwortung verwendet werden.
- Ohne Wahlkreise, Natur- und Landschaftsschutzgebiete und Landschaftsverbände sind es gut 8.000: http://tinyurl.com/ycwa2mdk

Was die Hierarchisierung angeht, muss noch genauer untersucht werden, inwiefern die verschiedenen Einheiten mit der jeweils höheren sie enthaltenen Einheit verknüpft sind. So sind derzeit 60 ehemalige Ämter direkt mit NRW selbst verknüpft, siehe http://tinyurl.com/yc6dpb5n. Diese Ämter müssen noch einem Regierungsbezirk zugeordnet werden. (**Update**: *Mittlerweile wurde beschlossen, Ämter nicht (mehr) in der Systematik zu benutzen.*)

### Regierungsbezirke

Alle fünf aktuellen sowie die zwei historischen Regierungsbezirke sind in Wikidata verzeichnet: http://tinyurl.com/ycsk8ojg

### Kreise

Es sind derzeit ca. 100 (historische wie aktuelle) Kreise in NRW als solche in Wikidata erfasst: http://tinyurl.com/y83xuajp

Alle 31 aktuell bestehenden Kreise ([Query](http://tinyurl.com/y8ck7qqs)) haben eine Menge von Informationen. Beispiele:
- [Wappen](http://tinyurl.com/ybxc6j78)
- URL der offiziellen Webseite
- [Lagekarte](http://tinyurl.com/yadt8g7c)
- [GND-Nummer](http://tinyurl.com/yd4dz2yc).

#### To Do

- [Liste der ehemaligen NRW-Kreise](https://de.wikipedia.org/wiki/Kategorie:Ehemaliger_Landkreis_in_Nordrhein-Westfalen) durchgehen und nötigen Daten ("liegt in Verwaltungseinheit", Wappen etc.) ergänzen. (Bis "M" bereits viel erledigt.)

### Kreisfreie Städte

Es sind alle 22 kreisfreien Städte vorhanden (http://tinyurl.com/yamlmqbf) mit vielerlei Informationen, zum Beispiel:
- [Wappen](http://tinyurl.com/y9vmeuv6)
- [Lagekarte](http://tinyurl.com/y7ctek3q)
- [Einwohnerzahl](http://tinyurl.com/y9dc3llw)
- [GND-Nummern](http://tinyurl.com/y8rd3grh)

### Stadtteile

- 7710 Stadtteile in NRW in Wikidata: http://tinyurl.com/yc4tyzp6
- ~538~ 565 dieser Stadtteile ist derzeit eine GND-ID zugeordnet: http://tinyurl.com/ycbmqnrm

### Ämter

**Update**: *Wie oben erwähnt, wurde mittlerweile beschlossen, Ämter nicht (mehr) in der Systematik zu benutzen.*

Die Abdeckung mit historischen Ämtern in NRW sieht gut aus. Allerdings müssen noch Datenergänzungen vorgenommen werden.

#### Beispiele

- [Amt Altenbeken](http://www.wikidata.org/wiki/Q478872) im alten [Kreis Paderborn](https://www.wikidata.org/wiki/Q1787449)
- [Amt Bestwig](https://www.wikidata.org/wiki/Q478970) ist noch keinem Regierungsbezirk zugewiesen.

#### To Do
- Ca. 60 historische Ämter müssen zum Teil noch einem Regierungsbezirk zugeordnet werden, siehe http://tinyurl.com/yc6dpb5n.
- Darüber hinaus gibt es noch gut 80 Ämter, wo generell eine Verweis auf NRW oder eine Untereinheit fehlt, siehe https://de.wikipedia.org/wiki/Kategorie:Ehemaliges_Amt_in_Nordrhein-Westfalen.