*Bisher sammeln wir erst einmal Ideen und Gedanken, wie wir Qualität sichern und welche Testmöglichkeiten es gibt*

**QS und Testing nach den Quality Gates**

### Qualitätssicherung:
+ Pair Programming (haben wir schon gemacht :-))
+ Anforderungen prüfen (Vollständigkeit, Konkretheit)
+ Beschreiben der Komponenten (Quality Gate Q4)

### Testing: parallel zur Implementierung werden Testfälle erstellt
+ Statische Testverfahren wie Codeanalyse
+ JUnit-Tests (Quality Gate Q4) - eine Quelle: https://spring.io/guides/gs/testing-web
+ Testen durch Außenstehende (inkl. Checkliste, was das Online-Umfragesystem können soll)

=> eine weitere Quelle: https://docs.spring.io/spring-boot/docs/1.5.2.RELEASE/reference/html/boot-features-testing.html

Integrationstests und automatisierte Tests zu aufwendig/gehen zu weit?


### Statische Codeanalyse mit PMD:
Beim ersten Run von PMD:

![PMD](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/364b4e67-fe36-4453-8e44-b196e67a5fb7)

Beim zweiten Run von PMD nach ein paar Changes:

![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/8da08cbc-6939-4fb1-bd2a-9c69c02bfeeb)

**Fazit:**

Ein paar Violation-Hinweise waren wirklich sinnvoll wie Hinweise, dass lokale Variablen final sein könnten oder dass der Pfad in SurveyErrorController static sein könnte. Jedoch ist schon bemerkbar, dass PMD ein paar Eigenheiten von Spring Boot nicht kennt. Ein Beispiel hierfür ist der Vorschlag, die Test-Klassen private zu machen. Mache ich diese private, wird der Modifier unterringelt und es kommt die Fehlermeldung, dass dieser Modifier hier nicht erlaubt ist. Auch die leeren Konstruktoren benötigt Spring Boot in den Entities. Diese werden aber mehrfach als Violation aufgeführt. Zu den Violations in Documentation würde ich persönlich sagen: Das ist Geschmackssache. Ich möchte nicht jede Deklaration einer Variable extra kommentieren, denn diese sind selbsterklärend. Die wichtigsten Methoden, die Erklärungsbedarf haben, sind bereits entsprechend kommentiert.

### Code Review Checklist:
+ Functionality: Does the code work as expected?
+ Complexity: Are there any areas where code could be simplified?
+ Naming conventions: Is everything properly and clearly named? A code review template can be especially helpful in this area.
+ Comments and documentation: Are there any parts of the code that need further explanation?
+ Consistency: Does the code make sense throughout?
+ Context: Does the code fit within the company guidelines and the larger picture of the project?
+ Adaptability: Will the code be easy to change for future improvements?

