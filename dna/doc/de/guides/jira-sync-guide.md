<!--
@license
Copyright (c) dnaCopyrightHolder

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Leitfaden Jira-Sync

Wie die Epics und Tickets eines PM-Repos mit Jira im Gleichschritt
bleiben, in beide Richtungen. Das Repo bleibt die Quelle der Wahrheit; in
Jira lesen die Stakeholder den Plan, und dort werden die Sprints geplant.

## @what Wissen, was nach Jira geht <a id="know-what-goes-to-jira"></a>

- Die Epics und die Tickets gehen nach Jira: die Dateien in
  `pm/<lang>/<quarter>/epics` und `pm/<lang>/<quarter>/tickets` des
  aktuellen Quartals, ohne `000-index.md`
- Jedes Epic ist ein Vorgang vom Typ `Epic`, jedes Ticket ein Vorgang vom
  Typ aus `issueTypes.ticket`, verknüpft mit seinem Epic: dem Epic, das es
  unter `Zahlt ein auf` nennt. Ein Epic hat mehrere Tickets
- Auch fertige Tickets und Epics gehen nach Jira: Der Push legt den
  Vorgang an und schließt ihn gleich. Ein fertiges Ticket kommt in keinen
  Sprint, außer seine Datei nennt einen aktiven oder künftigen
- Ein Ticket oder Epic, das im Repo fertig und in Jira geschlossen ist,
  hat den Sync verlassen: Jira kann einen geschlossenen Vorgang
  schreibschützen
- Sie gehen, sobald ihr Branch gepusht ist, nicht erst nach dem Merge:
  Was committet und gepusht ist, geht nach Jira, siehe
  [Den Coding-Agenten den Sync anstoßen lassen](#let-the-coding-agent-trigger-the-sync)
- Jeder Vorgang trägt das Label des Repos, daran erkennt der Sync, welche
  Vorgänge zu ihm gehören, und die Labels seiner Datei, siehe
  [Die Labels kennen](#know-the-labels)
- Der Text, der nach Jira geht, kommt aus einer Sprachfassung, festgelegt
  in `jira.jsonc`; die anderen Fassungen folgen durch Übersetzung
- Schätzung und Status eines Epics kommen aus seinen Tickets: Die
  Schätzung ist ihre Summe, und das Epic ist fertig, sobald alle seine
  Tickets fertig sind. Jeder Sync bringt sie zuerst in Takt, so folgt
  Jira den Tickets, ohne dass jemand das Epic von Hand weiterzieht
- Vorgänge, die in Jira angelegt wurden, kommen auch ins Repo: Der Sync
  listet sie, und sie bekommen eine Datei in jeder Sprache. Ein Vorgang,
  den ein anderer Branch angelegt hat, gehört nicht dazu, siehe
  [Die Zustände lesen](#read-the-states)

## @trigger Den Coding-Agenten den Sync anstoßen lassen <a id="let-the-coding-agent-trigger-the-sync"></a>

- Nichts wird von selbst abgeglichen: Der Coding-Agent stößt jeden Sync
  mit den Befehlen von `gg jira` an, wenn die Arbeit es verlangt
- Epics und Tickets gehen nach Jira, sobald ihr Branch gepusht ist:
  Gleich nach `gg do push`, oder jedem anderen Push des Branches, führt
  der Agent `gg jira push <Dateien>` für die Epics und Tickets aus, die
  er angelegt oder geändert hat, mit Namen und ohne erneute Nachfrage:
  Er zeigt den Probelauf und überträgt mit `--write`
- `gg jira push` verweigert, solange der Branch nicht gepusht ist, also
  keinen Upstream hat oder Commits, die der Upstream noch nicht hat, und
  bei Dateien mit nicht committeten Änderungen. Der Hauptbranch, der
  Branch, den `repoBranch` in `jira.jsonc` nennt, Standard ist `main`,
  braucht keinen Upstream
- Danach committet der Agent die Dateien, die der Push auf ihren
  Jira-Schlüssel umbenannt hat, auf demselben Branch, so wie das Repo
  committet, und pusht den Branch erneut; sie erreichen den Hauptbranch
  mit dem Ticket, siehe
  [Einem neuen Epic oder Ticket seine Jira-Nummer geben](#give-a-new-epic-or-ticket-its-jira-number)
- Die Links in Jira zeigen auf den Hauptbranch, `repoBranch`: Sie
  funktionieren, sobald das Ticket gemergt ist
- `gg jira status` zeigt einen Vorgang, den ein anderer Branch angelegt
  hat, als `on a branch`. Schreibe nie eine Datei für ihn: Er kommt mit
  seinem Branch
- Immer wenn der Agent die Arbeit in einem PM-Repo mit `jira.jsonc`
  beginnt, führt er zuerst `gg jira status` aus und überträgt, was
  `new in repo` oder `changed in repo` und committet und gepusht ist:
  Tickets ohne Nachfrage, Epics nach der Regel weiter unten. Er sagt dem
  Nutzer, was er übertragen hat. Das fängt auf, was eine frühere Sitzung
  oder ein Publish liegen gelassen hat, z. B. ein Ticket, das nach
  seinem Publish auf fertig gesetzt wurde
- Auch Entwickler gleichen ab, nicht nur das Projektmanagement: Der
  Agent jedes Entwicklers überträgt die Tickets, die er angelegt oder
  geändert hat
- Epics legt nur das Projektmanagement an und ändert sie: Ein neues Epic
  oder ein geänderter Epic-Text erreicht Jira erst, wenn das
  Projektmanagement es freigibt. Der Agent eines Entwicklers überträgt
  ein Epic nur, wenn seine einzigen Änderungen die Schätzung, der
  Status und die Zeilen seines Abschnitts `Tickets` sind, die es von
  seinen Tickets nimmt
- Ein Ticket mit Code, das veröffentlicht und auf fertig gesetzt wurde,
  siehe den [PM-Repo-Leitfaden](pm-repo-guide.md#finish-a-ticket), geht
  wie jedes geänderte Ticket hinaus: Der Push schließt den Vorgang in
  Jira. Sein Epic folgt, sobald alle seine Tickets fertig sind
- `--all`, jede neue oder geänderte Datei, nur, wenn der Nutzer es
  verlangt, und übertragen erst, wenn er dem Probelauf zugestimmt hat
- Fehlt `JIRA_TOKEN` oder lehnt Jira es ab, führt der Agent von sich aus
  `gg jira token` aus und zeigt dem Entwickler dessen Anleitung. Er
  fragt nie im Chat nach dem Token und gibt es nie aus, und er macht
  weiter, sobald das Token gesetzt ist

## @sprints Die Sprints kennen <a id="know-the-sprints"></a>

- Der Sync legt nie einen Sprint an; die Sprints werden in Jira angelegt,
  auf dem Board aus `board` in `jira.jsonc`
- Ein Ticket nennt seinen Sprint im Feld `Sprint` seiner Statustabelle:
  was vor dem ersten Komma steht, z. B. `ABC-2026-49/50` aus
  `ABC-2026-49/50, Primärstory`. Jeder Push setzt das Ticket in diesen
  Sprint, wenn es ihn auf dem Board gibt und er aktiv oder künftig ist.
  Der Name passt genau oder ohne Rücksicht auf Groß- und
  Kleinschreibung, ein führendes `Sprint` zählt nicht
- Ein abgeschlossener oder nicht vorhandener Sprint wird gemeldet, nie
  angelegt: Der Push vermerkt ihn, und das Ticket wird behandelt wie
  eines ohne Sprint
- Ein Ticket ohne Sprint oder mit einem Platzhalter wie `offen`, `-` oder
  `n. n.` bleibt in seinem aktiven oder künftigen Sprint in Jira; ist es
  in keinem Sprint oder nur in abgeschlossenen, kommt es in den Sprint aus
  `sprint` in `jira.jsonc`, z. B. den Sprint, aus dem das Team plant
- Ein Ticket, dessen Feld `Sprint` `Backlog` nennt — ohne Rücksicht auf
  Groß- und Kleinschreibung, vor dem ersten Komma —, ist in Jira in
  keinem Sprint: Der Push sucht keinen Sprint, setzt das Ticket nie in den
  Sprint aus `sprint` und nimmt es aus einem aktiven oder künftigen
  Sprint heraus, in dem es steckt; er vermerkt `moved to the backlog`.
  `backlog` in `jira.jsonc` nennt die Wörter, die für das Backlog stehen,
  Standard `Backlog`
- Ohne `board` wird der Sprint, den ein Ticket nennt, nicht übertragen;
  der Push vermerkt das
- Ein in Jira geänderter Sprint ist eine Änderung in Jira: `pull --write`
  übernimmt seinen Namen ins Ticket, und die Datei geht mit `--resolved`
  hinaus. Hat Jira ein Ticket, das einen Sprint nennt, aus seinem Sprint
  genommen, schreibt `pull --write` `Backlog` ins Feld
- Der Probelauf von `push` zeigt ein Ticket, dessen Sprint sich ändert,
  mit `(sprint A → B)`, und eines, das er aus seinem Sprint nähme, mit
  `(sprint A → Backlog)`
- Epics sind in keinem Sprint

## @labels Die Labels kennen <a id="know-the-labels"></a>

- Die Zeile `Labels` der Statustabelle wird in beide Richtungen
  abgeglichen; `statusFields.labels` nennt die Zeile, Standard ist
  `Labels`
- Jeder Push setzt die Labels des Vorgangs auf die Labels der Zeile,
  dazu das Label des Repos. Das Label des Repos, `label` in
  `jira.jsonc`, kennzeichnet die Vorgänge des Repos und steht nie in der
  Zeile
- Ein in Jira gesetztes oder entferntes Label ist eine Änderung in Jira:
  `pull --write` übernimmt es in die Zeile jeder Sprachfassung und, wenn
  es neu ist, in `labels.md` jeder Sprache. Gib einem neuen Label dort
  seine Zeile; die Datei geht mit `--resolved` hinaus
- Führe vor einem Push mit `--resolved` immer zuerst `pull` aus: Der
  Push setzt die Labels des Vorgangs auf die Zeile und würde ein Label
  entfernen, das es nur in Jira gibt
- Ein Label enthält in Jira keine Leerzeichen: Schreibe es klein und mit
  Bindestrichen, wie der
  [PM-Repo-Leitfaden](pm-repo-guide.md#group-tickets-by-labels) sagt
- `current-sprint` und `next-sprint` sind Labels wie jedes andere: Der
  Sprint eines Tickets kommt aus seinem Feld `Sprint`, siehe
  [Die Sprints kennen](#know-the-sprints)

## @setup Ihn einrichten <a id="set-it-up"></a>

- Der Sync ist der Befehl `gg jira` von gg; installiere gg, wie der
  Installationsleitfaden sagt
- Lege in Jira ein persönliches Zugriffstoken an und setze es als
  Umgebungsvariable `JIRA_TOKEN` der Person, deren Agent den Sync
  ausführt; schreibe es nie ins Repo. `gg jira token` gibt aus, wie, mit
  dem Link zur Token-Seite des Jira aus `jira.jsonc`. Der Sync arbeitet
  mit Jira Data Center und Server
- Trage den Jira-Namen jeder Person in `team/people.md` ein, als Feld
  `Jira`, siehe den [PM-Repo-Leitfaden](pm-repo-guide.md#know-the-team). Der
  Sync macht darüber aus dem Lead eines Epics oder Tickets den Bearbeiter
  des Vorgangs und zurück
- Lege `jira.jsonc` im Wurzelordner des Repos an:

```jsonc
{
  "baseUrl": "https://jira.example.com",
  "project": "ABC",
  "issueTypes": { "epic": "Epic", "ticket": "Story" },
  "label": "sample_pm",
  "language": "de",
  "sprint": 42,
  "board": 313,
  "backlog": ["Backlog"],
  "done": ["done", "Done"],
  "repoUrl": "https://dev.azure.com/org/project/_git/sample_pm",
  "repoBranch": "main",
  "fields": {
    "acceptanceCriteria": "customfield_14800",
    "sprint": "customfield_13800",
    "epicName": "customfield_10401",
    "epicLink": "customfield_10400",
    "estimate": "customfield_10106",
  },
  "sections": {
    "status": "Status",
    "acceptanceCriteria": "Akzeptanzkriterien",
    "contributesTo": "Zahlt ein auf",
    "epic": ["Epic", "Noch nicht", "Tickets", "Zahlt ein auf", "Fragen"],
    "ticket": ["Aufgabe", "Noch nicht", "Arbeitsschritte", "Betroffene Repos", "Zahlt ein auf", "Fragen"],
  },
  "statusFields": {
    "jira": "Jira",
    "status": "Status",
    "sprint": "Sprint",
    "lead": "Lead",
    "estimate": "Schätzung",
    "labels": "Labels",
  },
  "statuses": {
    "Entwurf": "10210", // Eingegangen
    "in Arbeit": "3", // In Progress
    "done": ["3", "10211"], // In Progress, Done
  },
  "placeholders": ["Bisher keine zugeordnet", "Bisher nichts benannt", "offen", "-"],
  "footer": "Quelle: {link} im Projektmanagement-Repo.",
}
```

- `baseUrl`, `project` — der Jira-Server und der Projektschlüssel
- `issueTypes` — der Vorgangstyp eines Epics und eines Tickets, mit
  seinem Namen oder seiner ID
- `label` — kennzeichnet die Vorgänge dieses Repos; meist der Name des
  Repos
- `language` — die Sprachfassung, deren Text nach Jira geht; Standard ist
  der erste Ordner in `pm`
- `sprint` — die ID des Sprints, in den ein Ticket kommt, solange es in
  keinem aktiven oder künftigen Sprint ist, siehe
  [Die Sprints kennen](#know-the-sprints); `null` für keinen
- `board` — die ID des Agile-Boards, dessen Sprints die Tickets nennen,
  siehe [Die Sprints kennen](#know-the-sprints); ohne sie wird der Sprint
  eines Tickets nicht übertragen
- `backlog` — die Wörter im Feld `Sprint`, die „in keinem Sprint"
  bedeuten, siehe [Die Sprints kennen](#know-the-sprints); Standard
  `["Backlog"]`
- `done` — die Statuswerte eines fertigen Epics oder Tickets; eine solche
  Datei, deren Vorgang den letzten Status seines Wegs aus `statuses`
  erreicht hat, ist `closed` und verlässt den Sync
- `repoUrl`, `repoBranch` — wohin die Links in Jira führen: Azure DevOps
  oder GitHub. `repoBranch` ist der Hauptbranch, Standard ist `main`:
  Dorthin führen die Links auch für ein Ticket, das von einem anderen
  Branch übertragen wurde
- `fields` — die IDs der benutzerdefinierten Felder: die
  Akzeptanzkriterien, der Sprint, der Epic-Name, den Jira für ein neues
  Epic verlangt, der Epic-Link eines Tickets und die Schätzung; `null`
  lässt eines weg. Ohne Feld für die Akzeptanzkriterien gehen sie in die
  Beschreibung
- `fields.estimate` — das Feld, in das die Schätzung als Zahl geht,
  z. B. Story Points: Ein Personentag ist ein Punkt
- `sections` — die Abschnittsnamen in der Sprache von `language`: die
  Statustabelle, die Akzeptanzkriterien, der Abschnitt, der das Epic
  eines Tickets nennt, und die Abschnitte, aus denen die Beschreibung
  eines Epics und eines Tickets besteht, in dieser Reihenfolge
- `statusFields` — die Feldnamen der Statustabelle; `labels` ist die
  Zeile der Labels, Standard ist `Labels`, siehe
  [Die Labels kennen](#know-the-labels)
- `statuses` — der Jira-Status zu jedem Status eines Epics oder Tickets.
  Gib die Status mit ihren IDs an, den Namen als Kommentar: Jira
  übersetzt die Namen der Status in die Sprache jedes Nutzers, ein Weg
  aus Namen funktioniert also nur für Nutzer mit derselben Sprache; die
  IDs sind für alle gleich. Wo Jira keinen direkten Übergang anbietet,
  gib den Weg an, z. B. `["3", "10211"]`. Gib jedem Status einen Weg, so
  wird ein Epic, dessen Tickets alle fertig sind, auch in Jira
  geschlossen
- `placeholders` — die Texte, die für nichts stehen: Ein Abschnitt oder
  eine Listengruppe, die nur einen davon enthält, bleibt aus der
  Beschreibung heraus. Der Standard deckt die üblichen deutschen und
  englischen schon ab, `Bisher keine zugeordnet`, `None assigned yet`,
  `offen`, `open`, `-`, `n. n.` und ähnliche; setze den Schlüssel nur
  für andere Formulierungen
- `footer` — die letzte Zeile der Beschreibung; `{link}` ist der Link auf
  die Datei
- Lies die IDs aus Jira, über eine Jira-Verbindung wie den Atlassian
  MCP-Server oder die REST-API: `/rest/api/2/field` listet die Felder,
  darunter `Epic Name` und `Epic Link`,
  `/rest/api/2/issue/createmeta/<project>/issuetypes` die Vorgangstypen
  und ihre Felder, `/rest/api/2/project/<project>/statuses` die Status
  jedes Vorgangstyps mit ihren IDs; die ID des Boards steht in seiner URL
  (`rapidView=313`), `/rest/agile/1.0/board/<board>/sprint` listet seine
  Sprints mit ihren IDs

## @issue Wissen, was aus einer Datei in Jira wird <a id="know-what-a-file-becomes-in-jira"></a>

| Epic oder Ticket | Jira |
| --- | --- |
| Titel, mit Präfix | Zusammenfassung; bei einem Epic auch der Epic-Name |
| Die Abschnitte aus `sections.epic` oder `sections.ticket` | Beschreibung, in Wiki-Markup, eine Überschrift je Abschnitt |
| Akzeptanzkriterien | Ihr eigenes Feld; Checkboxen werden zu `☐` und `☑` |
| Das Epic unter `Zahlt ein auf` eines Tickets | Der Epic-Link des Vorgangs |
| Lead | Bearbeiter, über die Jira-Namen aus `team/people.md` |
| Status | Jira-Status, entlang des Wegs aus `statuses` |
| Schätzung | Das Feld `fields.estimate`, wenn gesetzt, z. B. Story Points: Ein Personentag ist ein Punkt |
| Labels | Die Labels des Vorgangs, neben dem Label des Repos; ein in Jira geändertes Label kommt mit `pull --write` zurück |
| Sprint eines Tickets, vor dem ersten Komma | Der Sprint dieses Namens auf dem Board `board`, wenn er aktiv oder künftig ist |
| Die Datei | Ein Remote Link auf die Datei, und die Fußzeile |
| Was übertragen wurde | Eine unsichtbare Issue Property `pmRepo` mit dem Pfad, dem Branch des Pushs und den Hashes beider Seiten |

- Links im Text führen zu den Dateien des Repos
- Ein Jira-Schlüssel steht als reiner Text da, z. B. `ABC-123`, nie als
  Link: Jira verlinkt ihn selbst
- Ein Abschnitt oder eine Listengruppe, die nichts enthält oder nur
  einen Platzhalter aus `placeholders`, bleibt aus der Beschreibung
  heraus
- Checkboxen bleiben die Zeichen `☐` und `☑`, auch in der Beschreibung,
  siehe [Die Grenzen kennen](#know-the-limits)
- Die Statustabelle, die DoR und jeder Abschnitt, der nicht in `sections`
  steht, bleiben im Repo
- Jira behält den Sprint eines Tickets, das keinen nennt, siehe
  [Die Sprints kennen](#know-the-sprints)

## @states Die Zustände lesen <a id="read-the-states"></a>

`gg jira status` listet jedes Epic und Ticket und ändert nichts:

- `new in repo` — die Datei hat noch keine Jira-Nummer
- `changed in repo` — die Datei hat sich seit dem letzten Sync geändert
- `changed in Jira` — der Vorgang hat sich seit dem letzten Sync geändert
- `conflict` — beide haben sich geändert
- `not linked yet` — die Datei nennt eine Jira-Nummer, aber der Sync hat
  diesen Vorgang nie geschrieben
- `new in Jira` — ein Vorgang mit dem Label des Repos ohne Datei
- `on a branch` — ein Vorgang mit dem Label des Repos, dessen Datei auf
  einem anderen Branch liegt: Ein Push von diesem Branch hat ihn
  angelegt, und `status` nennt den Branch. Er ist kein neuer Vorgang:
  Schreibe nie eine Datei für ihn, er kommt mit seinem Branch
- `missing in Jira` — die Datei nennt einen Vorgang, den es nicht gibt
- `in sync` — nichts zu tun
- `closed` — die Datei ist fertig und der Vorgang hat seinen letzten
  Status erreicht: Sie hat den Sync verlassen, `pull` listet sie nicht und
  `push` überträgt sie nicht
- Ein Vorgang, dessen Typ nicht passt, z. B. eine frühere Story, die
  jetzt ein Epic ist, wird mit beiden Typen gezeigt; verschiebe ihn in
  Jira auf den richtigen Typ, bevor er übertragen werden kann

## @run Einen Sync durchführen <a id="run-a-sync"></a>

`/gg-jira` führt diese Schritte auf dem Hauptbranch oder auf einem
gepushten Branch des Repos aus; der Coding-Agent führt sie aus, wann
immer ein Branch mit einem neuen oder geänderten Epic oder Ticket
gepusht wurde und wenn der Nutzer die Änderungen aus Jira haben will:

1. Jedes Epic in Takt mit seinen Tickets bringen: Schätzung, Status
   und die Zeilen seines Abschnitts `Tickets`, in jeder Sprachfassung,
   wie `/gg-epic` es tut, siehe den
   [PM-Repo-Leitfaden](pm-repo-guide.md#keep-each-epic-in-step-with-its-tickets)
2. `gg jira status` — sehen, wo jedes Epic und Ticket steht
3. `gg jira pull` — sehen, was sich in Jira geändert hat: die geänderten
   Felder, und die Beschreibung und die Akzeptanzkriterien als
   Markdown-Entwürfe. `pull --write` übernimmt Sprint, Lead und Labels
   in jede Sprachfassung
4. Jede andere Änderung aus Jira in die Datei einarbeiten, in jeder
   Sprachfassung; für jeden Vorgang, der `new in Jira` ist, eine Datei
   schreiben, benannt `<key>-<title>.md` in Kleinbuchstaben, mit dem
   Schlüssel im Feld `Jira`: ein Epic nach `epics`, alles andere nach
   `tickets`. Für einen Vorgang, der `on a branch` ist, keine schreiben
5. Committen, was die Schritte 1, 3 und 4 geändert haben, so wie das
   Repo committet, und den Branch pushen: `gg jira push` verweigert
   Dateien mit nicht committeten Änderungen und einen Branch, der nicht
   gepusht ist
6. `gg jira push <Dateien>` — sehen, was nach Jira ginge: die Dateien der
   Schritte 1, 3 und 4 und die, die der Agent angelegt oder geändert hat.
   Tickets gehen ohne erneute Nachfrage; ein neues Epic oder ein
   geänderter Epic-Text wartet auf das Projektmanagement, siehe
   [Den Coding-Agenten den Sync anstoßen lassen](#let-the-coding-agent-trigger-the-sync)
7. `gg jira push <Dateien> --resolved <Datei> --write` — die Dateien
   übertragen; `--resolved` nennt jede Datei, deren Jira-Änderungen in
   den Schritten 3 und 4 eingearbeitet wurden, nie eine Datei ohne
   vorheriges `pull`. Epics gehen vor Tickets, so bekommt ein neues
   Ticket den Schlüssel seines neuen Epics
8. Die Dateien, die der Push umbenannt oder geändert hat, auf demselben
   Branch committen, so wie das Repo committet, und den Branch erneut
   pushen

- Das Token erscheint nie in der Ausgabe, im Repo oder im Commit
- Ohne Token, oder mit einem, das Jira ablehnt, gibt jeder `gg jira`-Befehl
  aus, wie man es einrichtet; der Agent zeigt dem Entwickler diese
  Anleitung von sich aus und macht weiter, sobald das Token gesetzt ist
- Eine Datei, die sich in Jira geändert hat, wird ohne `--resolved` nicht
  übertragen, so geht keine Änderung aus Jira verloren

## @numbers Einem neuen Epic oder Ticket seine Jira-Nummer geben <a id="give-a-new-epic-or-ticket-its-jira-number"></a>

- Ein neues Epic oder Ticket hat eine vorläufige Nummer, z. B. `004`
- Der erste Push legt den Vorgang an und ersetzt die Nummer durch den
  Jira-Schlüssel: im Dateinamen jeder Sprachfassung, `<key>-<title>.md`
  in Kleinbuchstaben, `<date>-<key>-<title>.md` für ein Ticket, das nach
  seinem Datum benannt ist, in der Titelzeile, im Feld `Jira` als Link auf
  den Vorgang, und in jedem Link und jeder Indexzeile, die auf die Datei
  zeigt
- Epics und Tickets werden getrennt gezählt: Der Jira-Schlüssel ersetzt
  nur die Nummer der Datei, die übertragen wird
- Nach `push --write` sind die umbenannten Dateien nicht committet:
  Committe sie auf demselben Branch, so wie das Repo committet, und
  pushe den Branch erneut; sie erreichen den Hauptbranch mit dem Ticket.
  Nicht committet oder nicht gepusht lassen sie sich nicht erneut nach
  Jira übertragen

## @conflicts Einen Konflikt auflösen <a id="resolve-a-conflict"></a>

- Ein Konflikt heißt, dass sich Datei und Vorgang seit dem letzten Sync
  beide geändert haben. Der Sync entscheidet nichts: Er zeigt beides
- Lies die Änderungen von `pull`, vergleiche sie mit der Datei und frage
  den Nutzer Punkt für Punkt, welche Seite gewinnt; bei einem Epic
  entscheidet das Projektmanagement
- Schreibe das Ergebnis in jede Sprachfassung und übertrage die Datei
  dann mit `--resolved`; Jira hält danach die zusammengeführte Fassung
- Ein in Jira von Hand geänderter Status ist auch ein Konflikt: Der
  Status kommt aus dem Repo

## @limits Die Grenzen kennen <a id="know-the-limits"></a>

- Jira Cloud wird nicht unterstützt: Es braucht eine E-Mail-Adresse und
  ein API-Token statt eines persönlichen Zugriffstokens
- Text, der in Jira getippt wird, kommt oft als HTML an; `pull` macht
  daraus einen Markdown-Entwurf, der gelesen werden muss, bevor er in die
  Datei geht
- Der Sync legt keine Sprints an; er ordnet Tickets nur einem aktiven
  oder künftigen Sprint aus `board` oder dem Sprint aus `jira.jsonc` zu
- Ein Epic oder Ticket eines älteren Quartals wird nicht abgeglichen:
  Nur das aktuelle Quartal zählt
- Checkboxen kommen in Jira als die Zeichen `☐` und `☑` an, nicht als
  Checkliste zum Abhaken: Jira Data Center hat ohne Plugin keine
  eigenen Checklisten
- Ein Branch, der nicht gepusht ist, wird nicht abgeglichen, ebenso
  wenig eine Datei mit nicht committeten Änderungen
- Die Links in Jira zeigen auf den Hauptbranch: Der Link eines Tickets,
  das von einem anderen Branch übertragen wurde, führt ins Leere, bis
  dieser Branch gemergt ist
