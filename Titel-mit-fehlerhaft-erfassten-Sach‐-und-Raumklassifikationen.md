Wenn bei NWBib Titeln Sach oder Raumklassifikationen falsch erfasst werden, dann führt es dazu dass keine Labels dazu übernommen werden können.

Mit dieser Abfrage kann man nach diese fehlerhaften Titel suchen: https://nwbib.de/search?location=&q=subject.label%3A%22https%3A%2F%2Fnwbib.de%2Fsubjects*%22+OR+spatial.label%3A%22https%3A%2F%2Fnwbib.de%2Fspatial*%22

Abfrageparameter:
Titel, in denen das Label der NWBib-Orts- oder Sachsystematik nicht gemappt werden konnte: `subject.label:"https://nwbib.de/subjects*" OR spatial.label:"https://nwbib.de/spatial*"`

Die fehlerhaften Klassifikationen müssen im Feld 084 entsprechend angepasst werden.

Auf den Detailseiten erkennt man die fehlerhaften Einträge durch die URL anstelle des Konzepts:

![grafik](https://github.com/user-attachments/assets/8e188586-56c3-416b-aba8-007258c39e9f)
