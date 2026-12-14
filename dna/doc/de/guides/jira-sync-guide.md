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
- Ein fertiges Ticket oder Epic, das noch nicht in Jira ist, bleibt
  draußen: Der Sync legt nie einen Vorgang für etwas an, das schon
  erledigt ist
- Jeder Vorgang trägt das Label des Repos, daran erkennt der Sync, welche
  Vorgänge zu ihm gehören
- Der Text, der nach Jira geht, kommt aus einer Sprachfassung, festgelegt
  in `jira.jsonc`; die anderen Fassungen folgen durch Übersetzung
- Schätzung und Status eines Epics kommen aus seinen Tickets: Die
  Schätzung ist ihre Summe, und das Epic ist fertig, sobald alle seine
  Tickets fertig sind. Jeder Sync bringt sie zuerst in Takt, so folgt
  Jira den Tickets, ohne dass jemand das Epic von Hand weiterzieht
- Vorgänge, die in Jira angelegt wurden, kommen auch ins Repo: Der Sync
  listet sie, und sie bekommen eine Datei in jeder Sprache

## @trigger Den Coding-Agenten den Sync anstoßen lassen <a id="let-the-coding-agent-trigger-the-sync"></a>

- Nichts wird von selbst abgeglichen: Der Coding-Agent stößt jeden Sync
  mit den Befehlen von `gg jira` an, wenn die Arbeit es verlangt
- Er überträgt die Dateien, die er gerade angelegt oder geändert hat,
  mit Namen: `gg jira push <Dateien>`. `--all`, jede neue oder geänderte
  Datei, nur, wenn der Nutzer es verlangt
- Er zeigt zuerst den Probelauf und überträgt mit `--write`, sobald der
  Nutzer zugestimmt hat
- Ein neues Epic erreicht Jira erst, wenn der Product Owner es freigibt:
  Der Product Owner schreibt die Epics. Ein Ticket oder eine Änderung von
  Schätzung oder Status geht, wenn der Nutzer des Agenten zustimmt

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
- Ohne `board` wird der Sprint, den ein Ticket nennt, nicht übertragen;
  der Push vermerkt das
- Ein in Jira geänderter Sprint ist eine Änderung in Jira: `pull --write`
  übernimmt seinen Namen ins Ticket, und die Datei geht mit `--resolved`
  hinaus
- Der Probelauf von `push` zeigt ein Ticket, dessen Sprint sich ändert,
  mit `(sprint A → B)`
- Epics sind in keinem Sprint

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
  "done": ["done", "Done"],
  "repoUrl": "https://dev.azure.com/org/project/_git/sample_pm",
  "repoBranch": "main",
  "fields": {
    "acceptanceCriteria": "customfield_14800",
    "sprint": "customfield_13800",
    "epicName": "customfield_10401",
    "epicLink": "customfield_10400",
    "estimate": null,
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
  },
  "statuses": {
    "Entwurf": "Eingegangen",
    "in Arbeit": "In Progress",
    "done": ["In Progress", "Done"],
  },
  "footer": "Quelle: {link} im Projektmanagement-Repo.",
}
```

- `baseUrl`, `project` — der Jira-Server und der Projektschlüssel
- `issueTypes` — der Vorgangstyp eines Epics und eines Tickets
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
- `done` — die Statuswerte eines fertigen Epics oder Tickets; eine solche
  Datei ohne Jira-Schlüssel bleibt aus dem Sync heraus
- `repoUrl`, `repoBranch` — wohin die Links in Jira führen: Azure DevOps
  oder GitHub
- `fields` — die IDs der benutzerdefinierten Felder: die
  Akzeptanzkriterien, der Sprint, der Epic-Name, den Jira für ein neues
  Epic verlangt, der Epic-Link eines Tickets und die Schätzung; `null`
  lässt eines weg. Ohne Feld für die Akzeptanzkriterien gehen sie in die
  Beschreibung
- `sections` — die Abschnittsnamen in der Sprache von `language`: die
  Statustabelle, die Akzeptanzkriterien, der Abschnitt, der das Epic
  eines Tickets nennt, und die Abschnitte, aus denen die Beschreibung
  eines Epics und eines Tickets besteht, in dieser Reihenfolge
- `statusFields` — die Feldnamen der Statustabelle
- `statuses` — der Jira-Status zu jedem Status eines Epics oder Tickets.
  Wo Jira keinen direkten Übergang anbietet, gib den Weg an, z. B.
  `["In Progress", "Done"]`. Gib jedem Status einen Weg, so wird ein
  Epic, dessen Tickets alle fertig sind, auch in Jira geschlossen
- `footer` — die letzte Zeile der Beschreibung; `{link}` ist der Link auf
  die Datei
- Lies die IDs aus Jira, über eine Jira-Verbindung wie den Atlassian
  MCP-Server oder die REST-API: `/rest/api/2/field` listet die Felder,
  darunter `Epic Name` und `Epic Link`,
  `/rest/api/2/issue/createmeta/<project>/issuetypes` die Vorgangstypen
  und ihre Felder; die ID des Boards steht in seiner URL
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
| Schätzung | Das Feld `fields.estimate`, wenn gesetzt, z. B. Story Points |
| Sprint eines Tickets, vor dem ersten Komma | Der Sprint dieses Namens auf dem Board `board`, wenn er aktiv oder künftig ist |
| Die Datei | Ein Remote Link auf die Datei, und die Fußzeile |
| Was übertragen wurde | Eine unsichtbare Issue Property `pmRepo` mit dem Pfad und den Hashes beider Seiten |

- Links im Text führen zu den Dateien des Repos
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
- `missing in Jira` — die Datei nennt einen Vorgang, den es nicht gibt
- `in sync` — nichts zu tun
- Ein Vorgang, dessen Typ nicht passt, z. B. eine frühere Story, die
  jetzt ein Epic ist, wird mit beiden Typen gezeigt; verschiebe ihn in
  Jira auf den richtigen Typ, bevor er übertragen werden kann

## @run Einen Sync durchführen <a id="run-a-sync"></a>

`/gg-epic` führt diese Schritte aus; der Coding-Agent führt sie aus,
wann immer er Epics oder Tickets angelegt oder geändert hat und der
Nutzer sie in Jira haben will:

1. Jedes Epic in Takt mit seinen Tickets bringen: Schätzung und Status,
   in jeder Sprachfassung, siehe den
   [PM-Repo-Leitfaden](pm-repo-guide.md#keep-each-epic-in-step-with-its-tickets)
2. Epics für die Tickets anbieten, die keines haben; der Product Owner
   nimmt jeden Vorschlag an, ändert ihn oder lehnt ihn ab, siehe den
   [PM-Repo-Leitfaden](pm-repo-guide.md#derive-the-epics-from-the-tickets)
3. `gg jira status` — sehen, wo jedes Epic und Ticket steht
4. `gg jira pull` — sehen, was sich in Jira geändert hat: die geänderten
   Felder, und die Beschreibung und die Akzeptanzkriterien als
   Markdown-Entwürfe. `pull --write` übernimmt Sprint und Lead in jede
   Sprachfassung
5. Jede andere Änderung aus Jira in die Datei einarbeiten, in jeder
   Sprachfassung; für jeden Vorgang, der neu in Jira ist, eine Datei
   schreiben, benannt `<key>-<title>.md` in Kleinbuchstaben, mit dem
   Schlüssel im Feld `Jira`: ein Epic nach `epics`, alles andere nach
   `tickets`
6. `gg jira push <Dateien>` — sehen, was nach Jira ginge: die Dateien der
   Schritte 1, 2 und 5 und die, die der Agent angelegt oder geändert hat.
   Die Freigabe einholen, wie
   [Den Coding-Agenten den Sync anstoßen lassen](#let-the-coding-agent-trigger-the-sync)
   sagt
7. `gg jira push <Dateien> --resolved <Datei> --write` — die
   freigegebenen Dateien übertragen; `--resolved` nennt jede Datei, deren
   Jira-Änderungen in Schritt 5 eingearbeitet wurden. Epics gehen vor
   Tickets, so bekommt ein neues Ticket den Schlüssel seines neuen Epics
8. Die geänderten Dateien committen wie jede andere Änderung des Repos

- Das Token erscheint nie in der Ausgabe, im Repo oder im Commit
- Ohne Token, oder mit einem, das Jira ablehnt, gibt jeder `gg jira`-Befehl
  aus, wie man es einrichtet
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

## @conflicts Einen Konflikt auflösen <a id="resolve-a-conflict"></a>

- Ein Konflikt heißt, dass sich Datei und Vorgang seit dem letzten Sync
  beide geändert haben. Der Sync entscheidet nichts: Er zeigt beides
- Lies die Änderungen von `pull`, vergleiche sie mit der Datei und frage
  den Nutzer Punkt für Punkt, welche Seite gewinnt; bei einem Epic
  entscheidet der Product Owner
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
