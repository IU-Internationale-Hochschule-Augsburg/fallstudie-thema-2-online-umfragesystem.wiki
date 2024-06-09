### Gliederung:
+ Klonen des Projekts
+ Projekt auschecken
+ Gradle einrichten
+ Eigene Encryption durchführen
+ Datenbank in die IDE einbinden

-----------------------------------------------------------------------------------------------------

#### Klonen des Projekts:
+ Zuerst die URL in HTTPS im github-Repository kopieren

![HTTPS Link](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/d4e32d89-a7b8-4fad-9fec-be5271d2ddd5)
+ Daraufhin ggf. noch einen neuen Ordner erstellen und im Terminal in den entsprechenden Ordner gehen, wo das Projekt dann schlussendlich liegen soll
+ Dort dann den Command **"git clone [github-Link]"** ausführen
+ Das Projekt sollte nun erfolgreich geklont sein

#### Projekt auschecken:
+ Zuerst die IDE öffnen. Bei mir ist es standardmäßig IntelliJ
+ Nun auf **Open Project** klicken und den Ordner heraussuchen, in den man das Projekt geklont hat 
+ Daraufhin das Projekt auf der Ordnerebene **fallstudie-thema-2-online-umfragesystem** öffnen

![Ordner-Ebene](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/7de04868-8031-4488-8043-2d4b98abe25f)

+ In IntelliJ wird man dann gefragt, ob man dem Projekt vertrauen kann; dort dann auf **Trust Project** klicken
+ Nun unten rechts (in der alten Version) und oben links (in der neueren Version) auf das Git-Symbol klicken und den entsprechenden Branch (normalerweise main, bei mir aktuell create-cloud-database) mit einem Klick auf den Branch und dann auf **Checkout** auschecken

![Checkout](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/6807abef-37b2-4753-bd52-a8894f3cc56e)

#### Gradle einrichten:
+ Nun das Projekt noch einmal schließen und auf einer tieferen Ebene öffnen: **fallstudie-thema-2-online-umfragesystem => MVP => survey-application** (Oft erscheint da auch noch ein schwarzes Code-Symbol)

![tiefere Ordner-Ebene](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/e7a70849-721d-4a37-960b-d3afce138832)

+ Dann erscheint ein Fenster **Open or Import Project**. Die Auswahlmöglichkeiten sind: Open as Gradle Project oder as Maven Project. Bitte einmal **Gradle Project** auswählen
+ Daraufhin die Settings von IntelliJ öffnen und in der Suchleiste nach **Gradle** suchen. Dort coretto-17 hinzufügen (ggf. vorher downloaden) und die Auswahl speichern.

![Gradle Settings](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/88534330-2afb-4f26-a0e2-59911ae388d7)

+ Nun bitte die Run Configurations öffnen:

![Run Config](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/36a9ce91-072e-420a-a9f8-4e61e363f0ed)

+ ...und über das +-Symbol ein neue Run Configuration für Spring Boot hinzufügen:

![Spring Boot Run Config](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/97fa28da-1567-4e53-8194-44a2be830740)

+ Die Configuration sollte dann vorerst wie folgt aussehen:

![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/6ea6c30a-8152-41dc-8011-937488cd8d37)

+ Also noch einmal Java 17 auswählen, **-cp survey-application.main** auswählen und noch folgenden Pfad für die ausführbare Klasse angeben: **com.surveymaster.SurveyApplication**

+ Dann die Eingaben speichern und die Run Configurations wieder schließen


#### Eigene Encryption durchführen:
Beschreibung folgt morgen (11.06.2024)


#### Datenbank in die IDE einbinden:
+ Rechts am seitlichen Rand in IntelliJ auf das Database-Symbol klicken
+ Dann über einen Klick auf das **+-Symbol => Data Source => PostgreSQL** eine neue Data Source anlegen
+ Daraufhin bitte einige Angaben zur Datenbank und den entsprechenden Anmeldedaten tätigen:

![Data Source Eingaben](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/55492191-1f4e-4ff9-b082-3526b2f021f7)


Diese sind auch hier zu finden: https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/wiki

+ Nun ggf. noch fehlende Driver installieren, wenn IntelliJ das mit einem **Download missing driver files** anbietet
+ Dann auf '**Test Connection** klicken. Wenn dies erfolgreich war, dann auf **Apply** oder **OK** klicken und die Datenbank ist fertig eingebunden


