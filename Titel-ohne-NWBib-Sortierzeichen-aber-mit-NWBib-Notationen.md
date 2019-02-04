*Ende 2015 wurde einmal nach einer monatlich aktualisierten Liste der Titel mit 700n aber ohne NWBib-Sortierzeichen in 078n gefragt. Zusaätzlich gab es Anforderungen, diese Titel nach Informationen aus 070b, 070 und 070a (korrigierende/katalogisierende/liefernde Institution) zu filtern. Die Informationen aus diesen Feldern wurden deshalb in den lobid-Daten ergänzt, damit sie über die API tagesaktuell abfragbar sind. Hier eine Überblick über relevante Abfragen.*

## 1. Titel ohne NWBib-Sortierzeichen aber mit mindestens einer NWBib-Notation

1. [Alle Titel ohne NWBib-Sortierzeichen aber mit mindestens einer NWBib-Notation](http://lobid.org/resources/search?q=subject.source.id%3A%28%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib%22+OR+%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%22%29+AND+NOT+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22)
2. [Alle Titel aus 1.), die eine als letztes modifizierende Institution angegeben haben](http://lobid.org/resources/search?q=subject.source.id%3A%28%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib%22+OR+%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%22%29+AND+NOT+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+_exists_%3AdescribedBy.modifiedBy.id)
3. [Alle Titel aus 1.), die keine als letztes modifizierende Institution angegeben haben aber eine katalogisierende Institution](http://lobid.org/resources/search?q=subject.source.id%3A%28%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib%22+OR+%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%22%29+AND+NOT+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+NOT+_exists_%3AdescribedBy.modifiedBy+AND+_exists_%3AdescribedBy.sourceOrganization.id)

## 2. Als letztes von NWBib-Redaktionsbibliotheken modifizierte Titel

Titel aus 1.2., 
   1. [die als letztes von der ULB Bonn (DE-5) modifiziert wurden](http://lobid.org/resources/search?q=subject.source.id%3A%28%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib%22+OR+%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%22%29+AND+NOT+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+describedBy.modifiedBy.id%3A%22http%3A%2F%2Flobid.org%2Forganisations%2FDE-5%23%21%22)
   2. [die als letztes von der ULB Münster (DE-6) modifiziert wurden](http://lobid.org/resources/search?q=subject.source.id%3A%28%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib%22+OR+%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%22%29+AND+NOT+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND++describedBy.modifiedBy.id%3A%22http%3A%2F%2Flobid.org%2Forganisations%2FDE-6%23%21%22)
   3. [die als letztes von der ULB Düsseldorf (DE-61) modifiziert wurden](http://lobid.org/resources/search?q=subject.source.id%3A%28%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib%22+OR+%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%22%29+AND+NOT+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+describedBy.modifiedBy.id%3A%22http%3A%2F%2Flobid.org%2Forganisations%2FDE-61%23%21%22)


## 3. Titel ohne modifizierende Institution, die von NWBib-Redaktionsbibliotheken erstellt wurden

Titel aus 1.3,
1. [die von der ULB Bonn (DE-5) katalogisiert wurden](http://lobid.org/resources/search?q=subject.source.id%3A%28%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib%22+OR+%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%22%29+AND+NOT+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+NOT+_exists_%3AdescribedBy.modifiedBy+AND+describedBy.sourceOrganization.id%3A%22http%3A%2F%2Flobid.org%2Forganisations%2FDE-5%23%21%22)
2. [die von der ULB Münster (DE-6) katalogisiert wurden](http://lobid.org/resources/search?q=subject.source.id%3A%28%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib%22+OR+%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%22%29+AND+NOT+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+NOT+_exists_%3AdescribedBy.modifiedBy+AND+AND+describedBy.sourceOrganization.id%3A%22http%3A%2F%2Flobid.org%2Forganisations%2FDE-6%23%21%22)
3. [die von der ULB Düsseldorf (DE-61) katalogisiert wurden](http://lobid.org/resources/search?q=subject.source.id%3A%28%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib%22+OR+%22http%3A%2F%2Fpurl.org%2Flobid%2Fnwbib-spatial%22%29+AND+NOT+inCollection.id%3A%22http%3A%2F%2Flobid.org%2Fresources%2FHT014176012%23%21%22+AND+NOT+_exists_%3AdescribedBy.modifiedBy+AND+describedBy.sourceOrganization.id%3A%22http%3A%2F%2Flobid.org%2Forganisations%2FDE-61%23%21%22)

## Erläuterungen

Die hier genutzten relevanten Abfragen sind:
- Titel, in denen die NWBib-Orts- oder Sachsystematik genutzt wird: `subject.source.id:("http://purl.org/lobid/nwbib" OR "http://purl.org/lobid/nwbib-spatial")`
- Titel, die _nicht_ der NWBib zugerechnet sind (d.h. ohne `078n`): `NOT inCollection.id:"http://lobid.org/resources/HT014176012#!"`
- Titel mit Angabe einer modifizierenden Instution: `_exists_:describedBy.modifiedBy.id`
- Titel mit Angabe einer katalogisierenden institution: `_exists_:describedBy.sourceOrganization.id`
- Titel, die von einer bestimmten Institution zuletzt modifiziert wurden: `describedBy.modifiedBy.id:"http://lobid.org/organisations/{isil}#!"`, z.B. `describedBy.modifiedBy.id:"http://lobid.org/organisations/DE-5#!"`
- Titel, die keine modifizierende Institution besitzen und von einer bestimmten Institution zuletzt modifiziert wurden: `NOT _exists_:describedBy.modifiedBy AND describedBy.sourceOrganization.id:"http://lobid.org/organisations/{isil}#!"`, z.B. `NOT _exists_:describedBy.modifiedBy AND describedBy.sourceOrganization.id:"http://lobid.org/organisations/DE-5#!"`