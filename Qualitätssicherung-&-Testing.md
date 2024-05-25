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



### Code Review Checklist:
+ Functionality: Does the code work as expected?
+ Complexity: Are there any areas where code could be simplified?
+ Naming conventions: Is everything properly and clearly named? A code review template can be especailly helpful in this area.
+ Comments and documentation: Are there any parts of the code that need further explanation?
+ Consistency: Does the code make sense throughout?
+ Context: Does the code fit within the company guidelines and the larger picture of the project?
+ Adaptability: Will the code be easy to change for future improvements?

