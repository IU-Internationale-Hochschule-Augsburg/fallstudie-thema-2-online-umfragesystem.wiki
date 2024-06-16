### Gliederung:
+ Klonen des Projekts
+ Projekt auschecken
+ Gradle einrichten
+ Eigene Encryption mit Jasypt durchführen
+ Datenbank in die IDE einbinden

-----------------------------------------------------------------------------------------------------

#### Klonen des Projekts:
+ Zuerst die URL in HTTPS im github-Repository kopieren

![HTTPS Link](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/d4e32d89-a7b8-4fad-9fec-be5271d2ddd5)
+ Daraufhin ggf. noch einen neuen Ordner erstellen und im Terminal mit **cd [Ordner]** in den entsprechenden Ordner gehen, wo das Projekt dann schlussendlich liegen soll
+ Dort dann den Command **"git clone [github-Link]"** ausführen
+ Das Projekt sollte nun erfolgreich geklont sein

--------------------------------------------------------------------------------------------------------------

#### Projekt auschecken:
+ Zuerst die IDE öffnen. Bei mir ist es standardmäßig IntelliJ
+ Nun auf **Open Project** klicken und den Ordner heraussuchen, in den man das Projekt geklont hat 
+ Daraufhin das Projekt auf der Ordnerebene **fallstudie-thema-2-online-umfragesystem** öffnen

![Ordner-Ebene](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/7de04868-8031-4488-8043-2d4b98abe25f)

+ In IntelliJ wird man dann gefragt, ob man dem Projekt vertrauen kann; dort dann auf **Trust Project** klicken
+ Nun unten rechts (in der alten Version) und oben links (in der neueren Version) auf das Git-Symbol klicken und den entsprechenden Branch (normalerweise main, bei mir aktuell create-cloud-database) mit einem Klick auf den Branch und dann auf **Checkout** auschecken

![Checkout](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/6807abef-37b2-4753-bd52-a8894f3cc56e)

---------------------------------------------------------------------------------------------------------

#### Gradle einrichten: _ggf. muss man ab und an Gradle neu laden/aktualisieren_
+ Nun das Projekt noch einmal schließen und auf einer tieferen Ebene öffnen: **fallstudie-thema-2-online-umfragesystem => MVP => survey-application** (Oft erscheint da auch noch ein schwarzes Code-Symbol)

![tiefere Ordner-Ebene](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/e7a70849-721d-4a37-960b-d3afce138832)

+ Dann erscheint ein Fenster **Open or Import Project**. Die Auswahlmöglichkeiten sind: Open as Gradle Project oder as Maven Project. Bitte einmal **Gradle Project** auswählen
+ Daraufhin die Settings von IntelliJ öffnen und in der Suchleiste nach **Gradle** suchen. Dort coretto-17 hinzufügen (ggf. vorher downloaden) und die Auswahl speichern.

![Gradle Settings](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/88534330-2afb-4f26-a0e2-59911ae388d7)

+ Nun bitte die Run Configurations öffnen:

![Run Config](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/36a9ce91-072e-420a-a9f8-4e61e363f0ed)

+ ...und über das +-Symbol eine neue Run Configuration für Spring Boot hinzufügen:

![Spring Boot Run Config](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/97fa28da-1567-4e53-8194-44a2be830740)

+ Die Configuration sollte dann vorerst wie folgt aussehen:

![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/6ea6c30a-8152-41dc-8011-937488cd8d37)

+ Also noch einmal Java 17 auswählen, **-cp survey-application.main** auswählen und noch folgenden Pfad für die ausführbare Klasse angeben: **com.surveymaster.SurveyApplication**

+ Dann die Eingaben speichern und die Run Configurations wieder schließen

-------------------------------------------------------------------------------------------------------------

#### Eigene Encryption mit Jasypt durchführen: _Die eckigen Klammern "[ ]" müssen ebenfalls mit gelöscht/ausgetauscht werden_
+ Zuerst muss das jasypt.jar file online unter folgendem Link heruntergeladen werden: https://mvnrepository.com/artifact/org.jasypt/jasypt/1.9.3
+ Ist die Webseite aufgerufen, so klickt an dann unter **Files** auf **jar**:

![jar file](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/b873cd4d-96ad-4d68-a34a-bc9921714d13)

+ Nun geht man mit dem Command **cd [Downloads]** in der Kommandozeile in den Ordner, wo man das .jar-file gespeichert hat (Bei mir ist es Downloads)
+ Dann führt man einen weiteren Command wie folgt aus: **java -cp jasypt-1.9.3.jar org.jasypt.intf.cli.JasyptPBEStringEncryptionCLI "input=[plain password/data to be encrypted]" "password=[secret key used in encrypting data]" "algorithm=PBEWITHHMACSHA512ANDAES_256" "ivGeneratorClassName=org.jasypt.iv.RandomIvGenerator"**
+ Das sollte dann der Output sein:

![Output jasypt](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/bc3103c5-3b96-4331-aedb-0065de70466e)

+ Der lange Schlüssel unter **OUTPUT** muss dann kopiert werden und mit einem ENC() in die Datei application.yaml eingefügt werden. Dabei muss der bisherige Schlüssel herausgenommen werden, denn dieser ist nur für mich:

![Pfad](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/b16ee2ca-5116-46f5-8f59-b90cd3612942)

![ENC](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/00203239-ec81-412f-a494-1d322dba11ab)

#### Zwei verschiedene Möglichkeiten, das zweite, festgelegte Passwort ebenfalls nicht zu veröffentlichen:
![grafik](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/0292a2d6-5169-43e5-b1d9-a86234aa9b41)

Zum Kopieren der Commands:
+ -Djasypt.encryptor.password=[festgelegtes Passwort aus der Kommandozeile]

#### Sources für die Encryption:
Obidiagha, S. (2020). Data Encryption on Spring Boot application.properties file. https://stanleyobi.medium.com/data-encryption-on-spring-boot-application-properties-file-bf6ecb644bfe.

Techie, J. (2021). Spring Boot Password Encryption using Jasypt. https://medium.com/@javatechie/spring-boot-password-encryption-using-jasypt-e92eed7343ab.

------------------------------------------------------------------------------------------------------

#### Datenbank in die IDE einbinden:
+ Rechts am seitlichen Rand in IntelliJ auf das Database-Symbol klicken
+ Dann über einen Klick auf das **+-Symbol => Data Source => PostgreSQL** eine neue Data Source anlegen

![Data Source](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/292eda08-97d0-4ee7-815e-a0057c82c076)

+ Daraufhin bitte einige Angaben zur Datenbank und den entsprechenden Anmeldedaten tätigen. Diese sind auch hier zu finden: https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/wiki

![Data Source Eingaben](https://github.com/IU-Internationale-Hochschule-Augsburg/fallstudie-thema-2-online-umfragesystem/assets/166111939/55492191-1f4e-4ff9-b082-3526b2f021f7)

+ Nun ggf. noch fehlende Driver installieren, wenn IntelliJ das mit einem **Download missing driver files** anbietet
+ Dann auf **Test Connection** klicken. Wenn dies erfolgreich war, dann auf **Apply** oder **OK** klicken und die Datenbank ist fertig eingebunden