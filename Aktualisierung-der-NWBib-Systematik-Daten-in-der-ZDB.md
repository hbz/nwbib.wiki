Es gibt [etwa 13.700 NWBib-Titel mit einer Orts- oder Sachnotation, die aus der ZDB kommen](https://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014846970%23%21%22+AND+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+%28+_exists_%3Aspatial+OR+subject.source%3A%22https%3A%2F%2Fnwbib.de%2Fsubjects%22+%29).

## Beispiel
[HT015041175](https://lobid.org/resources/HT015041175) bzw. ZDB-ID [2276385-5](http://ld.zdb-services.de/resource/2276385-5):

### Vorher (ZDB-MARC21)
```xml
<datafield tag="084" ind1=" " ind2=" ">
  <subfield code="a">99 ; Köln</subfield>
  <subfield code="a">794010</subfield>
  <subfield code="2">nwbib</subfield>
</datafield>
```

### Nachher

```xml
<datafield tag="084" ind1=" " ind2=" ">
  <subfield code="a">Köln</subfield>
  <subfield code="0">https://nwbib.de/spatial#Q365</subfield>
  <subfield code="2">nwbib</subfield>
</datafield>

<datafield tag="084" ind1=" " ind2=" ">
  <subfield code="a">Einzelne Hochschulen</subfield>
  <subfield code="0">https://nwbib.de/subjects#N794010</subfield>
  <subfield code="2">nwbib</subfield>
</datafield>
```

## Format der Update-Datei

Wir könnten – angelehnt an die Update-Datei für hbz01 – folgendes liefern. Zwei tab-separierte Spalten mit den Werten in der zweiten Spalte in Anführungszeichen und kommasepariert:

```tsv
2276385-5	"Köln$$0https://nwbib.de/spatial#Q365", "Einzelne Hochschulen$$0https://nwbib.de/subjects#N794010"
```

## Ergebnis

PicaPlus:

```xml
<ppxml:tag id="045Z" occ="">
  <ppxml:subf id="b">nwbib</ppxml:subf>
  <ppxml:subf id="a">Weilerswist</ppxml:subf>
  <ppxml:subf id="u">https://nwbib.de/spatial#Q240039</ppxml:subf>
</ppxml:tag>
<ppxml:tag id="045Z" occ="">
  <ppxml:subf id="b">nwbib</ppxml:subf>
  <ppxml:subf id="a">Landesbeschreibungen</ppxml:subf>
  <ppxml:subf id="u">https://nwbib.de/subjects#N102000</ppxml:subf>
</ppxml:tag>
```

MARC/XML:

```xml
<datafield tag="084" ind1=" " ind2=" ">
  <subfield code="a">Weilerswist</subfield>
  <subfield code="0">https://nwbib.de/spatial#Q240039</subfield>
  <subfield code="2">nwbib</subfield>
</datafield>
<datafield tag="084" ind1=" " ind2=" ">
  <subfield code="a">Landesbeschreibungen</subfield>
  <subfield code="0">https://nwbib.de/subjects#N102000</subfield>
  <subfield code="2">nwbib</subfield>
</datafield>
```
