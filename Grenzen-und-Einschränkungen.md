Bei unserem Online-Umfrage-Tool ist es wichtig, dass wir sinnvolle Grenzen setzen, um mögliche Fehlerquellen zu vermeiden.

| Einschränkung/Grenze | Wurde das schon umgesetzt? |
|----------------------|----------------------------|
| Maximal-Anzahl der möglichen Antwortoptionen für Radiobutton und Checkbox | Ja, das wurde bereits in JS eingebettet in HTML/Thymeleaf umgesetzt. |
| Löschen der Antwortoptionen | Ja, es können nur Optionen gelöscht werden, wenn welche vorhanden sind. |
| Maximale Länge von Benutzereingaben | Ja, ist von Timon erledigt worden. |
| Minimale Länge von Benutzereingaben | Müssen wir das eingrenzen? |
| Maximal-Anzahl der erstellten Umfragen | Noch nicht umgesetzt |
| Start- und Enddatum bei der Umfragen-Erstellung | Ja, die auswählbaren Daten wurden bereits eingeschränkt. |
| Maximal-Anzahl an Fragen pro Umfrage | Noch nicht umgesetzt |
| Erlaubte Zeichen in Benutzereingaben | Müssen wir das machen? Es könnte wohl SQL-Injection und Cross-Site-Scripting verhindern bzw. davon das Risiko minimieren. |
| Vermeidung von Duplikaten | Müssen/Wollen wir das umsetzen/abfangen? |
| Zeitbegrenzungen für Umfragen | Das wäre vermutlich eher eine Zukufntsaussicht. |

Der Datentyp der Eingaben an sich wird nicht eingeschränkt. Es können beliebige Character sein, ob Zahlen oder Buchstaben. 