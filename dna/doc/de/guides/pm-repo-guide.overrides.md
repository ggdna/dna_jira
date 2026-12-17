## @tools Die Epics und Tickets mit Jira abgleichen <a id="sync-the-epics-and-tickets-with-jira"></a>

- Die Epics und die Tickets gehen nach Jira; ein Epic ist ein Vorgang vom
  Typ `Epic`, jedes seiner Tickets ein Vorgang, der mit ihm verknüpft ist.
  Auch fertige gehen mit und werden dort gleich geschlossen
- `jira.jsonc` im Wurzelordner des Repos hält die Einstellungen des
  Syncs; nur ein Repo, das sie hat, gleicht ab
- Der [Leitfaden Jira-Sync](jira-sync-guide.md) sagt, wie. Nichts wird von
  selbst abgeglichen: Der Coding-Agent stößt jeden Sync mit `gg jira` an;
  `/gg-jira` führt die ganze Runde aus
- Epics und Tickets gehen nach Jira, sobald ihr Branch gepusht ist,
  siehe [Nachdem ein Ticket gepusht ist](#after-a-ticket-is-pushed);
  `gg jira push` verweigert, solange der Branch nicht gepusht ist oder
  die Dateien nicht committet sind. Die Links in Jira zeigen auf den
  Hauptbranch: Sie funktionieren, sobald das Ticket gemergt ist
- Immer wenn der Agent die Arbeit im Repo beginnt, führt er zuerst
  `gg jira status` aus, überträgt, was im Repo neu oder geändert und
  committet und gepusht ist, und sagt dem Nutzer, was er übertragen hat
- Einen Vorgang, den `gg jira status` als `on a branch` zeigt, hat ein
  anderer Branch angelegt: Schreibe nie eine Datei für ihn, er kommt
  mit seinem Branch
- Auch Entwickler gleichen ihre Tickets ab. Ein neues Epic oder ein
  geänderter Epic-Text erreicht Jira erst, wenn das Projektmanagement es
  freigibt; der Agent eines Entwicklers überträgt ein Epic nur, wenn
  seine einzigen Änderungen die Schätzung, der Status und die Zeilen
  seines Abschnitts `Tickets` sind
- `gg jira push` zieht den Vorgang entlang der Status von `jira.jsonc`
  weiter: Ein Ticket mit Code, das veröffentlicht und auf fertig gesetzt
  wurde, schließt sein Push in Jira, ebenso ein Epic, dessen Tickets
  alle fertig sind. Jeder Status braucht dort einen Weg in `statuses`
- Die Zeile `Labels` wird in beide Richtungen abgeglichen: Der Push
  setzt die Labels des Vorgangs, ein in Jira gesetztes oder entferntes
  Label kommt in die Zeile zurück und, wenn es neu ist, in `labels.md`.
  Das Label des Repos steht nie in der Zeile
- Die Schätzung geht in das Feld `fields.estimate` aus `jira.jsonc`,
  z. B. Story Points: Ein Personentag ist ein Punkt
- Jira-Schlüssel gehen als reiner Text nach Jira, und Abschnitte, die
  nichts oder nur einen Platzhalter enthalten, bleiben aus der
  Beschreibung heraus
- Fehlt `JIRA_TOKEN` oder wird es abgelehnt, zeigt der Agent von sich
  aus die Anleitung von `gg jira token`; er fragt nie im Chat nach dem
  Token
- Der Sprint, den ein Ticket in seinem Feld `Sprint` nennt, wird in Jira
  gesetzt, wenn es ihn dort gibt und er aktiv oder künftig ist. Ein
  Ticket ohne Sprint oder mit einem Platzhalter bleibt in seinem
  eingeplanten Sprint oder kommt in den Sprint aus `sprint` in
  `jira.jsonc`. Ein Ticket, dessen Feld `Backlog` nennt, ist in Jira in
  keinem Sprint: Der Push nimmt es aus einem Sprint heraus, in dem es
  steckt, und setzt es nie in den Sprint aus `sprint`; `backlog` in
  `jira.jsonc` nennt die Wörter, Standard `Backlog`. Der Sync legt nie
  einen Sprint an: Einen, den es nicht gibt, meldet er, statt ihn
  anzulegen. Epics sind in keinem Sprint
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

## @pushed Nachdem ein Ticket gepusht ist <a id="after-a-ticket-is-pushed"></a>

- Sobald der Branch gepusht ist, der ein neues oder geändertes Epic
  oder Ticket enthält, mit `gg do push` oder jedem anderen Push, bringt
  der Coding-Agent sie im selben Zug nach Jira, mit Namen und ohne
  erneute Nachfrage: Er zeigt den Probelauf, `gg jira push <Dateien>`,
  und überträgt mit `--write`
- Ein neues Epic oder ein geänderter Epic-Text wartet auf die Freigabe
  des Projektmanagements; `--all` nur, wenn der Nutzer es verlangt
- Danach committet er die Dateien, die der Push auf ihren
  Jira-Schlüssel umbenannt hat, auf demselben Branch, so wie das Repo
  committet, und pusht den Branch erneut; sie erreichen den Hauptbranch
  mit dem Ticket
- In einem Repo ohne `jira.jsonc` folgt auf den Push nichts
