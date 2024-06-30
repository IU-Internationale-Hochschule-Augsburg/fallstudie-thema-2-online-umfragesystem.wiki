### Infrastruktur- und Architektur-Übersicht
Infrastruktur und Abbildung der Model-View-Controller-Architektur:
![Architekturmodell](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/69def030-969d-4bbd-9589-f272df4f3c8d)

Mit diesem Markdown möchten wir einen kleinen Überblick über unsere Infrastruktur und das Zusammenspiel der einzelnen 
Komponenten geben.

+ **HTML** entspricht der View-Komponente (darüber hinaus verwenden wir auch CSS und Thymeleaf)
+ **Spring Boot** ist ein Framework, mit dem man Controller und Models (uvm.) mittels Annotations einfach implementieren
kann; mit Pfaden wird mitgeteilt, wie man View anspricht
+ Mittels **Java** wird das Model ausgelesen; es werden Objekte/Attribute in das Model hineingesteckt

