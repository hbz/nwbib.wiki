# Automatisches Matching

Alle Notationen, die [hier](https://github.com/hbz/nwbib/wiki/Wikidata-Matchingverfahren#%C3%9Cbersicht-textstrings-nach-notation) mit einem "a" in der letzten Spalte versehen sind, werden automatisch gematcht.

Ergebnis:

- [294.063](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+_exists_%3Aspatial) von [296.176 Einträgen mit den Notationen 99, 97, 96,36, 35 und einem GSW](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29) sind gematcht. Das sind **99,29%**
- Hier gibt es die [Liste nicht gematchter NWBib-Titel](http://lobid.org/resources/search?q=inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+coverage%3A%2899+OR+97+OR+96+OR+36+OR+35%29+AND+NOT+_exists_%3Aspatial) und hier die [Liste der darin enthaltenen GSW](https://gist.github.com/acka47/94227c2a13c7e284a9c2d07700e364d3)


# Manuelles Matching

Die anderen Notationen können manuell gematcht werden, siehe https://github.com/hbz/lobid-resources/issues/764#issuecomment-373403493 ff.

Status: noch nicht umgesetzt, https://github.com/hbz/lobid-resources/issues/880