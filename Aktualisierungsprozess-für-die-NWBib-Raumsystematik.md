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

# Alternativvorschlag für den Update-Prozess

Es haben sich einige Unzulänglichkeiten mit dem skizzierten Verfahren gezeigt.

* Es gibt kein automatisiertes Verfahren, das Änderungen im Testsystem aufsetzt (2.), sobald sich in Wikidata etwas geändert hat (1.).
* Neue IDs werden zeitnah für die Katalogisierung gebraucht. Teilweise wurden neue URIs bereits verwendet, bevor sie in der Systematik ergänzt wurden (siehe https://github.com/hbz/nwbib/issues/515).

Um diese Probleme zu adressieren, schlagen wir folgendes Verfahren für die Ergänzung eines neuen Ortes in der Systematik vor:

1. NWBib-Redakteur\*in entscheidet sich für die Ergänzung eines Ortes und ergänzt eine Aussage mit [NWBib ID (P6814)](https://www.wikidata.org/wiki/Property:P6814) bei dem entsprechenden Wikidata-Eintrag.
2. Redakteur\*in stößt einen Neuaufbau der Systematik im Testsystem an: https://test.nwbib.de/spatial (Da die Wikidata-Schnittstelle erst mit zeitlichem Verzug aktualisiert wird, werden die Änderungen teilweise erst am nächsten Tag sichtbar.)
3. Redakteur\*in kopiert Feldinhalt aus der Test-Systematik nach Aleph.
4. Ein automatischer Test benachrichtigt das lobid-Team, dass die Systematik erweitert wurde.
5. lobid-Team aktualisiert die Systematik im Produktionssystem. Bei möglicherweise unerwünschten Auswirkungen wird vorher die NWBib-Redaktion konsultiert.

Der Vorteil bei diesem Ansatz ist, dass die Aktualisierung der Systematik stattfindet, nachdem die neue Systematikstelle bereits in hbz01 verwendet wurde. Somit befinden sich in der Systematik immer und nur jene Stellen, die tatsächlich verwendet werden. Um das Verfahren einführen zu können, müsste lediglich die Möglichkeit ergänzt werden, dass NWBib-Redakteur\*innen die Systematik im Testsystem neu generieren können. 
 