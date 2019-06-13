[Knapp 12.000 NWBib-Titel mit einer Orts- oder Sachnotation](https://lobid.org/resources/search?q=spatial.source.id%3A%22https%3A%2F%2Fnwbib.de%2Fspatial%22+OR+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014846970%23%21%22+AND+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22) stammen aus der Zeitschriftendatenbank und müssen folglich dort aktualisiert werden. 

## Beispiel
HT015041175 bzw. ZDB-ID 2276385-5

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
  <subfield code="a">Q365 Köln</subfield>
  <subfield code="a">N794010 Einzelne Hochschulen</subfield>
  <subfield code="2">nwbib</subfield>
</datafield>
```

