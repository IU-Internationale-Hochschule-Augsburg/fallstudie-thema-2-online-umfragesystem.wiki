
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
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/6f0d3c87-75ba-41c5-90e1-f13f2dd32fbe)
#### Link teilen-Pop-Up:
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/358acebd-8d17-4256-9c23-79e95f96388d)
#### Add-Survey-View/Survey-Settings:
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/b8dad604-fed5-403e-87ec-08bf72e75689)
#### Questions-View:
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/579fa984-efe3-412a-98cc-b8546ebbfc07)
#### Add-Question-View/Edit-Question-View:
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/17cfbb24-68f8-491d-aa3d-8e9cde79b79a)
#### Error-Page:
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/15cc2a9b-81b4-427d-85de-d545f5d58e2a)
#### Participant-View:
##### Fragetyp: Open Text Response
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/2e44d80e-556e-4855-9611-df27162d6179)
##### Fragetyp: Radiobutton
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/50163e9f-ceed-4bd6-98b6-429f989473d2)
##### Fragetyp: Checkbox
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/806dbad5-178e-4c50-8208-fab399c839e7)
##### Abschließende Seite
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/821c73c0-e647-4614-a5ad-577f0dd9cbf7)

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
