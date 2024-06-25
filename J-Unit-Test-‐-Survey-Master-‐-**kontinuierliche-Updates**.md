# SurveyMaster: Testdokumentation

## Einführung

Dieses Dokument beschreibt die Gedanken hinter dem Testingprozess für das Online-Umfragetool _SurveyMaster_.

Grundsätzlich wird **eher breit als tief** getestet. Eine hohe Testabdeckung wird als höheres Gut eingeschätzt als die Abprüfung eines jeden Grenzfalls. Letztere werden zwar nicht vernachlässigt, aber aufgrund von ressourcenbasierten Beschränkungen gilt:

**Coverage > Depth**

Es werden außerdem nur **Controller- und Service-Klassen** getestet. Nur wo Methoden sind, können Testmethoden konstruiert werden.
Testbereiche sind:

* LoginController
* ParticipantSurveyController
* QuestionController
* QuestionService
* SurveyController
* SurveyErrorController
* SurveyService
* UserService

Grundsätzlich ist davon auszugehen, dass "good" und "bad" Inputs jeweils ein zufriedenstellendes Testergebnis liefern, d.h. ein richtiger (good) Wert muss funktionieren, ein falscher (bad) Wert darf nicht funktionieren. 

Ist dieser Zustand erreicht, gilt der Test als bestanden. Dann kann der nächste Test begonnen werden.


***


## Erster Unit Test: LoginControllerTest
Coverage bisher:
* LoginController: 71% methods, 65% lines covered
* LoginForm (depending): 33% methods, 33% lines covered
* RegisterForm (depending): 100% methods, 100% lines covered
* SurveyService (depending): 33% methods, 10% lines covered
* UserSettingsForm (depending): 12% methods, 12% lines covered



***

