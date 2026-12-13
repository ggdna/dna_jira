## @tools Die Stories mit Jira abgleichen <a id="sync-the-stories-with-jira"></a>

- Nur User Stories gehen nach Jira; Tickets bleiben im Repo, und eine
  Story verlinkt ihre Tickets
- `jira.jsonc` im Wurzelordner des Repos hält die Einstellungen des
  Syncs; nur ein Repo, das sie hat, gleicht seine Stories ab
- Der [Leitfaden Jira-Sync](jira-sync-guide.md) sagt, wie,
  `/gg-story` führt ihn aus: Er bringt Schätzung und Status jeder Story
  in Takt mit ihren Tickets, schlägt Stories für Tickets ohne Story vor,
  zeigt, was auf jeder Seite neu ist oder sich geändert hat, arbeitet die
  Änderungen aus Jira in die Stories ein, lässt den Product Owner
  freigeben, was nach Jira geht, und überträgt es mit `gg jira push`
- Den Sync startet der Product Owner oder die Projektleitung, nie ein
  Entwickler
- Eine neue Story erreicht Jira erst, wenn der Product Owner sie im Sync
  freigibt
- Eine Story, die in Jira ist und bei der sich nur Schätzung oder Status
  geändert haben, geht ohne Nachfrage nach Jira: `gg jira push` zieht den
  Vorgang entlang der Status von `jira.jsonc` weiter, so wird eine Story,
  deren Tickets alle fertig sind, auch in Jira geschlossen. Jeder Status
  einer Story braucht dort einen Weg in `statuses`
- Eine neue Story bekommt den Schlüssel, den Jira ihr gibt, in ihren
  Dateinamen, ihre Titelzeile und jeden Link auf sie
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
- Ein Repo, das seine Stories abgleicht, exportiert keine Tickets: Nur
  Stories gehen nach Jira
