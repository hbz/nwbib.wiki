# Hintergrund

Die aktuelle NWBib-Raumsystematik findet sich stets unter https://nwbib.de/spatial, die zugrundeliegende SKOS-Datei unter https://nwbib.de/spatial.ttl. Sie wird aus zwei Quellen generiert:

1. eine manuell gepflegten SKOS-Datei mit den Top-Level-Konzepten und jenen hierarchischen Beziehungen, die sich nicht in Wikidata abbilden lassen: https://github.com/hbz/nwbib/blob/master/conf/nwbib-spatial-conf.ttl
2. Aus den Wikidata-Einträgen mit der Property [P6814 NWBib-ID](https://www.wikidata.org/wiki/Property:P6814) inklusive – wenn vorhanden – Qualifier [P4900 Übergeordneter Begriff](https://www.wikidata.org/wiki/Property:P4900): https://w.wiki/Bui

# Update-Prozess

Für die Aktualisierung der Datei inklusive Begutachtungsprozess schlagen wir folgenden Prozess vor:

1. Eine oder beide Quellen der Systematik wurden angepasst.
2. Die Anpassungen werden a) in einem Branch umgesetzt und b) im Test-Sytem aufgesetzt.
3. Ein Link zum Testsystem und dem Diff der SKOS-Datei wird an die NWBib-Redaktion geschickt über diese beiden Mail-Adressen geschickt: nwbib@ulb.hhu.de und nwbib.ulb@uni-muenster.de
4. Die Begutachtung erfolgt arbeitsteilig. Sobald die NWBib-Redaktion die Änderungen positiv begutachtet hat, werden die Änderungen im Produktivsystem eingespielt. Falls die Begutachtung negativ ist, beginnt das Verfahren bei 1.), d.h. die Fehler in den Quellen werden korrigiert.

# Fragen

Reicht die Begutachtung eines Redaktionsmitglieds aus? Müssen sich die Kolleg\*innen in Düsseldorf und Münster bei jeder Anpassung absprechen? Wird das flexibel gehandhabt?