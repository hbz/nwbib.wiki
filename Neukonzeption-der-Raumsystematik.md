# Ziele

- hierarchische Darstellung der Raumnotationen nach Regierungsbezirken, Kreisen, Orten und Ortsteilen (entsprechend der Verwaltungsstruktur in NRW)
- keine Mehrfacheintragungen und Zusammenführung von Titeln zu einem Ortsteil vor und nach der Eingemeindung


# Methode: Normdaten anstatt Freitext

Eine Lösung sollte die genannten Ziele erreichen und möglichst nachhaltig sein. Aus der Perspektive des hbz bietet sich der Einsatz von Normdaten an.

# Anforderungen

- Abdeckung: Die Normdaten sollten alle Orte abdecken, die bis jetzt in der Ortsverschlagwortung genutzt wurden. Darüber hinaus sollten flächendeckend die Ortshierarchien enthalten sein.
- Erweiterbarkeit: Die Normdaten sollten durch die NWBib-Redaktion korrigiert und erweitert werden können.

# Wikidata

Das lobid-Team favorisiert die Nutzung von Wikidata als Normdatei.

## Vorteile

- Im Gegensatz zur GND enthält Wikidata Angaben zu Ortshierarchien bzw. eine einfache Möglichkeit fehlende Hierarchien zu ergänzen.
- Wikidata stellt eine kostenlose Infrastruktur zur Pflege und Versionierung der Nordmaten dar. Entwicklungskosten für eine mögliche NWBib-spezifische Lösung werden gespart.
- Wikidata enthält bereit seine Menge von Daten und Informationen, die im Nontext der NWBib genutzt werden können. Neben Namensformen, Hierarchien und Geokoordinaten sind dies z.B.:
   - Links zu Wappen und Bildern, die Im Kontext der NWBib angezeigt werden könnten
   - Links zu Wikipedia-Artikeln mit Beschreibungstexten über die Orte, die innerhalb der NWBib genutzt werden könnten.
   - Sonstige Informationen wie Einwohnerzahl, Wappen etc.
- Wikidata ist offen editierbar durch alle Interessierten. Dadurch sind hohe Aktualität und schnelle Korrekturen gewährleistet.

## Nachteile

- In Wikidata fehlende Orte und Hierarchien müssten durch das lobid-Team und die NWbib-Redaktion (halb-)automatisch ergänzt werden.
- Wikidata ist offen editierbar durch alle Interessierten. Dies ermöglicht die Ergänzung inkorrekter Informationen durch Dritte und Vandalismus.

## Abdeckung: Orte und Hierarchien

- Derzeit sind 70875 administrative Einheiten in NRW in Wikidata verzeichnet: http://tinyurl.com/y7mucqff). Darin sind auch Naturschutzgebiete und Wahlkreise enthalten, die im Kontext der NWBib (bisher) nicht für die Ortsverschlagwortung verwendet werden.
- Ohne Wahlkreise, Natur- und Landschaftsschutzgebiete und Landschaftsverbände sind es knapp 58.000: http://tinyurl.com/y9a9g4sj

Was die Hierarchisierung angeht, muss noch genauer untersucht werden, inwiefern die verschiedenen Einheiten mit der jeweils höheren sie enthaltenen Einheit verknüpft sind. So sind derzeit knapp 200 Einheiten direkt mit NRW selbst verknüpft, siehe http://tinyurl.com/y8r5c9x2. Insbesondere > 50 historische Ämter müssen zum Teil noch einem Regierungsbezirk zugeordnet werden, siehe http://tinyurl.com/yc6dpb5n.

### Regierungsbezirke

Alle fünf aktuellen sowie die zwei historischen Regierungsbezirke sind in Wikidata verzeichnet: http://tinyurl.com/ycsk8ojg

### Kreise

Es sind derzeit ca. 100 (historische wie aktuelle) Kreise in NRW als solche in Wikidata erfasst: http://tinyurl.com/y83xuajp

Alle 31 aktuell bestehenden Kreise ([Query](http://tinyurl.com/y8ck7qqs)) haben eine Menge von Informationen, z.B. [Wappen](http://tinyurl.com/ybxc6j78), URL der offiziellen Webseite, [Lagekarte](http://tinyurl.com/yadt8g7c), [GND-ID](http://tinyurl.com/yd4dz2yc).

#### To Do

- [Liste der ehemaligen NRW-Kreise](https://de.wikipedia.org/wiki/Kategorie:Ehemaliger_Landkreis_in_Nordrhein-Westfalen) durchgehen und nötigen Daten ("liegt in Verwaltungseinheit", Wappen etc.) ergänzen. (Bis "M" bereits viel erledigt.)

### Kreisfreie Städte

Query: http://tinyurl.com/yamlmqbf (Warum tauchen [Bonn](https://www.wikidata.org/wiki/Q586), [Bochum](https://www.wikidata.org/wiki/Q2103) und [Essen](https://www.wikidata.org/wiki/Q2066) nicht in der Ergebnisliste auf???)

### Ämter

#### Beispiele

- [Amt Altenbeken](http://www.wikidata.org/wiki/Q478872) im alten [Kreis Paderborn](https://www.wikidata.org/wiki/Q1787449)
- [Amt Bestwig](https://www.wikidata.org/wiki/Q478970) ist noch keinem Regierungsbezirk zugewiesen.

#### To Do
- Insbesondere > 50 historische Ämter müssen zum Teil noch einem Regierungsbezirk zugeordnet werden, siehe http://tinyurl.com/yc6dpb5n.
- Darüber hinaus gibt es noch gut 80 Ämter, wo generell eine Verweis auf NRW oder eine Untereinheit fehlt, siehe https://de.wikipedia.org/wiki/Kategorie:Ehemaliges_Amt_in_Nordrhein-Westfalen.

# Ein Workflow der Ortsverschlagwortung mit Wikidata

In diesem Abschnitt wird ein möglicher Workflow der NWBib-Ortsverschlagwortung mit Wikidata entworfen.

## Voraussetzung

- Freitexte aus Feld 700n (Notationen 99, 97, 96, 74, 72, 54, 52, 37, 36, 35, 28, 24, 14, 12, 10) sind auf Wikidata gemappt und im Aleph-System durch Q-IDs ausgetauscht worden.
- Ein UI zum Durchsuchen und Browsen der auf Wikidata basierenden Ortshierarchie ist verfügbar.

## Workflow

![wikidata-based workflow](https://app.syncwerk.de/f/81c73fcfc3/?raw=1)