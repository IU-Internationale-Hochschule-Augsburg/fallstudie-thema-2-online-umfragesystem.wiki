
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/c76b0a56-2489-44df-91ae-97ac87057eb1)
------------------------------------------------------------------

### Strukturidee:

Letztendlich gibt es zwei voneinander getrennte Anwendungen: der Fragebogen (Probanden-Sicht) und das Admin-Verwaltungstool (Forschenden-Ansicht)
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/bd91ec66-649c-4c93-8450-cc8ff83976cb)

Im Hintergrund steht eine [Datenbank](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/wiki/Datenbankstruktur-(inkl.-ER%E2%80%90Modell)). Diese könnte Tabellen für die Nutzer, Umfragen, Fragen und Antworten haben.

Aktuell verwenden wir eine embedded Datenbank namens H2. Diese lässt sich leicht integrieren und wir müssen keinen extra Server instanziieren. Darüber hinaus hat sie eine grafische Oberfläche über https://localhost:8080/h2-console. 

### Farbschema:

| Variante 1                                                    | Variante 2                                                |
|---------------------------------------------------------------|-----------------------------------------------------------|
| ![324276772-054a3ab5-0186-445d-9942-c8f09090e8d7](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/69e702cd-b921-4336-b24c-795d3a0d3de1) | ![324276782-5a716f29-3f14-43c1-9b1a-cc1dc3593518](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/2b9744c6-5195-44a2-a324-305d9bea9b4b) |

### Design der HTML-Seiten:
#### Survey-Admin-View:
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/0668232a-5da1-49a8-a0cd-589a415865e9)
#### Add-Survey-View/Survey-Settings:
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/8275b4c2-79a9-459a-99de-98bf776123e8)
#### Questions-View:
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/babad8d9-9239-47aa-8122-74d97c460694)
#### Add-Question-View:
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/9a48bd36-c478-4ca8-a3db-40fad7bfc5dd)
#### Participant-View:
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/ae85469a-f57e-4234-8383-8e57a57933bf)


### Überlegte und dann tatsächlich gewählte Programmiersprachen
#### Überlegte Sprachen:
+ Python inkl. Django und Flaks
+ JS mit Express.js
+ Ruby mit Ruby on Rails

#### Überlegte Datenbanken:
+ MySQL oder PostgreSQL
+ MongoDB
+ SQLite

#### Konkrete Idee:
+ Frontend: HMTL mit Thymleaf, CSS und JS
+ Backend: Java Spring Boot
+ Datenbank: H2 mit SQL
