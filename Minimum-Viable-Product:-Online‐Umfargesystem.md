***Diese Beschreibung des MVPs wurde von uns gemeinsam in einem Meeting erarbeitet!***

### Minimum Viable Product (MVP)
#### 1. Einleitung
Das Online-Umfragesystem ist ein einfaches System, das es Nutzern wie Studenten oder Forschende ermöglicht, schnell
und unkompliziert Umfragen zu erstellen und Antworten zu erfassen. Mit dieser Beschreibung wollen wir ein gemeinsames
Verständnis des Minimum Viable Products festhalten.

Unser MVP soll alle Grundfunktionalitäten, die für ein Umfragesystem notwendig sind, zur Verfügung stellen. Dabei lässt es
sich einteilen in eine Probanden- und Forschenden-Ansicht.

#### 2. Zielsetzung
Unser Ziel ist es, zügig unser MVP als ein lauffähiges System zu entwickeln, welches einfach zu testen, anzupassen
und zu erweitern ist. Durch die schnelle Implementierung möchten wir schnell die grundlegende Komponente testbar machen.
Weitere Features aus dem Storyboard möchten wir dann nach und nach hinzufügen und parallel testen.

Darüber hinaus möchten wir ein benutzerfreundliches System zur Verfügung stellen, mit dem Umfragen einfach erstellt werden
können. 

#### 3. Benutzeroberfläche inkl. Funktionalitäten
Forschenden-Ansicht:
![](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/blob/main/Aufgaben/MVP%20Benutzeroberfl%C3%A4che%20Forschender.jpg)

Probanden-Ansicht:
![](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/blob/main/Aufgaben/MVP%20Benutzeroberfl%C3%A4che%20Proband.jpg)

#### 4. Technologie
Wir möchten Spring Boot in Kombination mit der JPA als Backend verwenden. Als Datenbank möchten wir vorerst eine 
embedded Datenbank wie bspw. H2 verwenden. Diese hat zum Vorteil, dass sie einfach zu integrieren ist und dass sie eine
grafische Oberfläche auf localhost:8080 zur Verfügung stellt. Für das Frontend möchten wir HTML mit Thymeleaf verwenden.
Für Feinheiten oder spezielle Features kommt evtl. React oder JS in Frage.

#### 5. Nächste Schritte
In den nächsten 1-2 Sprints möchten wir unser MVP implementieren und die Grundfunktionalität schaffen.
Parallel möchten wir dann mit dem Testing anfangen.

#### Ergebnis vom 19.04.2024
Wir haben uns vorerst für mein Schema entschieden. Timons war nicht falsch, nur komplizierter 💚.

Für unser definiertes Minimum Viable Product (MVP) (siehe .md-Datei im Aufgaben-Ordner auf dem Main-Branch) ist die Datenbankstruktur vorerst hinreichend (siehe Überlegung im Kommentar oben darüber). Wir nehmen vorerst an, dass man das Datenbankschema in Zukunft reengieeren muss.

---
MVP in Figma als Clickdummy:
https://www.figma.com/file/JQvpJiuFgGTGvvArfanjyX/Minimal-Viable-Product?type=design&node-id=0%3A1&mode=design&t=LTUU7S4y4fdgUG9w-1