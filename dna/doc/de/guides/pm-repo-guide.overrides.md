## @tools Die Epics und Tickets mit Jira abgleichen <a id="sync-the-epics-and-tickets-with-jira"></a>

- Die Epics und die Tickets gehen nach Jira; ein Epic ist ein Vorgang vom
  Typ `Epic`, jedes seiner Tickets ein Vorgang, der mit ihm verknüpft ist.
  Fertige, die noch nicht in Jira sind, bleiben draußen
- `jira.jsonc` im Wurzelordner des Repos hält die Einstellungen des
  Syncs; nur ein Repo, das sie hat, gleicht ab
- Der [Leitfaden Jira-Sync](jira-sync-guide.md) sagt, wie. Nichts wird von
  selbst abgeglichen: Der Coding-Agent stößt jeden Sync mit `gg jira` an,
  für die Dateien, die er gerade angelegt oder geändert hat, und überträgt
  sie, sobald der Nutzer zugestimmt hat; `/gg-epic` führt die ganze Runde
  aus
- Ein neues Epic erreicht Jira erst, wenn der Product Owner es freigibt
- Ein Epic oder Ticket, das in Jira ist und bei dem sich nur Schätzung
  oder Status geändert haben, geht ohne Nachfrage nach Jira: `gg jira
  push` zieht den Vorgang entlang der Status von `jira.jsonc` weiter, so
  wird ein Epic, dessen Tickets alle fertig sind, auch in Jira
  geschlossen. Jeder Status braucht dort einen Weg in `statuses`
- Der Sprint, den ein Ticket in seinem Feld `Sprint` nennt, wird in Jira
  gesetzt, wenn es ihn dort gibt und er aktiv oder künftig ist. Ein
  Ticket ohne Sprint oder mit einem Platzhalter bleibt in seinem
  eingeplanten Sprint oder kommt in den Sprint aus `sprint` in
  `jira.jsonc`. Der Sync legt nie einen Sprint an: Einen, den es nicht
  gibt, meldet er, statt ihn anzulegen. Epics sind in keinem Sprint
- Ein neues Epic oder Ticket bekommt den Schlüssel, den Jira ihm gibt, in
  seinen Dateinamen, seine Titelzeile und jeden Link darauf
- Ein Repo ohne `jira.jsonc` kann stattdessen Tickets exportieren: die
  nächsten Tickets einer Person als CSV-Datei, die Jira importiert,
  `pm/<lang>/<quarter>/exports/<yyyy>-<mm>-<dd>-<name>-sprint.csv`. Der
  [Leitfaden Jira-Export](jira-export-guide.md) sagt, wie,
  `/gg-jira-export` führt es aus: Er ordnet die offenen Tickets ohne
  Jira-Schlüssel über ihre Bereiche der Person zu, füllt einen Sprint
  anhand der Schätzungen und schreibt die Datei
- Die Person wird nur beim Export zugeordnet, nie in der Ticket-Datei
- Übersetze auch die Exporte: die Zusammenfassungen und Beschreibungen,
  nie die Kopfzeile, die Schlüssel, die IDs oder die Namen, damit Jira
  jeden davon importiert
