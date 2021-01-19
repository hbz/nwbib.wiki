# Hintergrund

Die aktuelle NWBib-Raumsystematik findet sich stets unter https://nwbib.de/spatial, die zugrundeliegende SKOS-Datei unter https://nwbib.de/spatial.ttl. Sie wird aus zwei Quellen generiert:

1. eine manuell gepflegten SKOS-Konfiugurationsdatei mit a) den Top-Level-Konzepten, b) jenen hierarchischen Beziehungen, die sich nicht in Wikidata abbilden lassen und c) Einträgen, die abweichend von den Wikidata-Datenb erfasst werden müssen: https://github.com/hbz/nwbib/blob/master/conf/nwbib-spatial-conf.ttl
2. Aus den Wikidata-Einträgen mit der Property [P6814 NWBib-ID](https://www.wikidata.org/wiki/Property:P6814) inklusive – wenn vorhanden – Qualifier [P4900 Übergeordneter Begriff](https://www.wikidata.org/wiki/Property:P4900): https://w.wiki/Bui

# Update-Prozess

Für die Aktualisierung der Datei inklusive Begutachtungsprozess wir der folgende Prozess anvisiert:

1. NWBib-Redakteur\*in entscheidet sich für die Ergänzung eines Ortes und ergänzt eine Aussage mit [NWBib ID (P6814)](https://www.wikidata.org/wiki/Property:P6814) bei dem entsprechenden Wikidata-Eintrag.
2. Redakteur\*in stößt einen Neuaufbau der Systematik im Testsystem an: https://test.nwbib.de/spatial (Da die Wikidata-Schnittstelle erst mit zeitlichem Verzug aktualisiert wird, werden die Änderungen teilweise erst am nächsten Tag sichtbar.)
3. Redakteur\*in kopiert Feldinhalt aus der Test-Systematik nach Aleph.
4. Ein automatischer Test benachrichtigt das lobid-Team, dass die Systematik erweitert wurde.
5. lobid-Team aktualisiert die Systematik im Produktionssystem. Bei möglicherweise unerwünschten Auswirkungen wird vorher die NWBib-Redaktion konsultiert.

Der Vorteil bei diesem Ansatz ist, dass die Aktualisierung der Systematik stattfindet, nachdem die neue Systematikstelle bereits in hbz01 verwendet wurde. Somit befinden sich in der Systematik immer und nur jene Stellen, die tatsächlich verwendet werden. 

Momentan sind die Schritte 1. bis 3. umgesetzt. Die Benachrichtigung über Änderungen, um den Neuafbau der Systematik zu starten findet derzeit noch über E-Mail statt.
 