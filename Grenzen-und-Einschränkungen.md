Bei unserem Online-Umfrage-Tool ist es wichtig, dass wir sinnvolle Grenzen setzen, um mögliche Fehlerquellen zu vermeiden.

| Einschränkung/Grenze | Wurde das schon umgesetzt? |
|----------------------|----------------------------|
| Maximal-Anzahl der möglichen Antwortoptionen für Radiobutton und Checkbox | Ja, das wurde bereits in JS eingebettet in HTML/Thymeleaf umgesetzt. Eine Frage hat max. 10 Antwortoptionen und mind. 2. |
| Löschen der Antwortoptionen | Ja, es können nur Optionen gelöscht werden, wenn welche vorhanden sind. |
| Maximale Länge von Benutzereingaben | Ja, ist von Timon erledigt worden. 256 Zeichen bei Input Feldern und Text Area 1024 Zeichen. |
| Minimale Länge von Benutzereingaben | Müssen wir das eingrenzen? Jaein, wir haben Pflichtfelder, Minimum ist ein Symbol. |
| Maximal-Anzahl der erstellten Umfragen | Noch nicht umgesetzt, 16 Umfragen. |
| Start- und Enddatum bei der Umfragen-Erstellung | Ja, die auswählbaren Daten wurden bereits eingeschränkt. Startdatum darf nicht in der Vergangenheit sein. Enddatum nur in der Zukunft (> 1 Tag lang). |
| Maximal-Anzahl an Fragen pro Umfrage | Noch nicht umgesetzt, aber 32 Fragen sind geplant. |
| Erlaubte Zeichen in Benutzereingaben | Müssen wir das machen? Es könnte wohl SQL-Injection und Cross-Site-Scripting verhindern bzw. davon das Risiko minimieren. Wir denken, dass UTF-8 ausreicht. |
| Vermeidung von Duplikaten | Müssen/Wollen wir das umsetzen/abfangen? Nein, das fangen wir nicht ab, da Duplikate in einer Umfrage eine gängige Methode ist. |

Der Datentyp der Eingaben an sich wird nicht eingeschränkt. Es können beliebige Character sein, ob Zahlen oder Buchstaben. 