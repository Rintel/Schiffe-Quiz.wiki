Es wurde eine BaseX-Server verwendet - ein XML Datenbank Server mit u.a. XQuery Processor.
Hier liegen die durch den LOD-Endpunkt via SPARQL-Queries bezogenen Daten vor.
Sie wurden unter Verwendung von XSLT und nach projekteigenem XML-Schema gefiltert und strukturiert, sodass ein Client diese mittels XQuery anfragen und  zum Generieren der Fragen und Antworten verwenden kann.
Die Kommunikation mit dem Server geschieht über REST.

Datenstruktur nach der Transformation

- Gallery
  - Painting
      - Title
      - Description
      - Actor
        - Name
        - birthYear
        - deathYear
      - Date
        - earliestDate
        - latestDate
      - Materials_techniques
      - resourceLink

### XQuery Beispiel-Anfragen:

```
doc("portraits_transformed.xml")/gallery/painting/actor/name
```
 -- liefert eine Liste aller künstler

```for $x in doc("portraits_transformed.xml")/gallery/painting/actor
where $x/name=<Künstlername>
return $x/birthYear
```
-- liefert Geburtstag eines Künstlers

### Client
Im Bereich des Frontends haben wir uns für einen Client basierend auf ReactJS entschieden. Dadurch konnten wir relativ schnell eine lauffähige “Quiz-Hülle” erstellen, welche zusätzlich die Handhabung der Fragen-Generierung übernahm.
Dieser kann über die Kommunikation mit dem RESTful Interface unseres BaseX Datenbank Servers auf den, gemäß unseres XML-Schemas gefilterten und strukturierten Datensatz, zugreifen, und somit die Antworten der Quizfragen auf dem Satz an Rohdaten der Stiftung Historische Museen Hamburg basieren.

