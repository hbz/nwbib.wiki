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

## Abdeckung: Orte und Hierarchien

Derzeit sind 70875 administrative Einheiten in NRW in WIkidata verzeichnet (http://tinyurl.com/y7mucqff). Die Abdeckung historischer Einheiten scheint gut zu sein.

### Beispiele

- [Amt Altenbeken](http://www.wikidata.org/wiki/Q478872) im alten [Kreis Paderborn](https://www.wikidata.org/wiki/Q1787449)


## Vorteile

- Im Gegensatz zur GND enthält Wikidata Angaben zu Ortshierarchien bzw. eine einfache Möglichkeit fehlende Hierarchien zu ergänzen.
- Wikidata stellt eine kostelnlose Infrastruktur zur Pflege und Versionierung der Nordmaten dar. Entwicklungskosten für eine mögliche NWBib-spezifische Lösung werden gespart.
- Wikidata enthält bereit seine Menge von Daten und Informationen, die im Nontext der NWBib genutzt werdn können. Neben Namensformen, Hierarchien und Geokoordinaten sind dies z.B.:
   - Links zu Bildern, die Im Kontext der NWBib angezeigt werden könnten
   - Links zu Wikipedia-Artikeln mit Beschreibungstexten über die Orte, die innerhalb der NWBib genutzt werden könnten.
   - Sonstige Informationen wie Einwohnerzahl, Wappen etc.
- Wikidata ist offen editierbar durch alle Interessierten. Dadurch sind hohe Aktualität und schnelle Korrekturen gewährleistet.

## Nachteile

- In Wikidata fehlende Orte und Hierarchien müssten durch das lobid-Team und die NWbib-Redaktion (halb-)automatisch ergänzt werden.
- Wikidata ist offen editierbar durch alle Interessierten. Dies ermöglicht die Ergänzung inkorrekter Informationen durch Dritte und Vandalismus.