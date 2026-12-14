<!--
@license
Copyright (c) dnaCopyrightHolder

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Jira sync guide

How the epics and tickets of a PM repo are kept in step with Jira, in both
directions. The repo stays the source of truth; Jira is where the
stakeholders read the plan and where the sprints are planned.

## @what Know what goes to Jira

- The epics and the tickets go to Jira: the files in
  `pm/<lang>/<quarter>/epics` and `pm/<lang>/<quarter>/tickets` of the
  current quarter, without `000-index.md`
- Each epic is an issue of the type `Epic`, each ticket an issue of the
  type of `issueTypes.ticket`, linked to its epic: the epic it names
  under `Contributes to`. An epic has several tickets
- A finished ticket or epic that is not in Jira yet stays out: the sync
  never creates an issue for something that is done already
- Each issue carries the label of the repo, which tells the sync which
  issues belong to it
- The text that goes to Jira comes from one language copy, set in
  `jira.jsonc`; the other copies follow by translation
- The estimate and the status of an epic come from its tickets: the
  estimate is their sum, and the epic is done once all its tickets are
  done. Each sync brings them in step first, so Jira follows the tickets
  without anyone moving the epic by hand
- Issues made in Jira come into the repo too: the sync lists them, and
  they get a file in every language

## @trigger Let the coding agent trigger the sync

- Nothing syncs by itself: the coding agent triggers every sync with the
  commands of `gg jira`, when the work calls for it
- It sends the files it just created or changed, by name:
  `gg jira push <files>`. `--all`, every file that is new or changed,
  only when the user asks for it
- It shows the dry run first and sends with `--write` once the user
  agreed
- A new epic reaches Jira only when the Product Owner approves it: the
  Product Owner writes the epics. A ticket or a change of estimate or
  status goes when the user of the agent agrees

## @sprints Know the sprints

- The sync never creates a sprint; the sprints are created in Jira, on
  the board of `board` in `jira.jsonc`
- A ticket names its sprint in the field `Sprint` of its status table:
  what comes before the first comma, e.g. `ABC-2026-49/50` of
  `ABC-2026-49/50, primary story`. Each push puts the ticket into that
  sprint when it exists on the board and is active or future. The name
  matches exactly or in any case, a leading `Sprint` does not count
- A sprint that is closed or does not exist is reported, never created:
  the push notes it, and the ticket is handled as one without a sprint
- A ticket without a sprint, or with a placeholder such as `offen`, `-`
  or `n. n.`, stays in its active or future sprint in Jira; in no sprint,
  or only in closed ones, it goes into the sprint of `sprint` in
  `jira.jsonc`, e.g. the sprint the team plans from
- Without `board` the sprint a ticket names is not sent; the push notes
  it
- A sprint changed in Jira is a change in Jira: `pull --write` takes its
  name into the ticket, and the file is pushed with `--resolved`
- The dry run of `push` shows a ticket whose sprint changes as
  `(sprint A → B)`
- Epics are in no sprint

## @setup Set it up

- The sync is the command `gg jira` of gg; install gg as the install
  guide says
- Create a personal access token in Jira and set it as the environment
  variable `JIRA_TOKEN` of the person whose agent runs the sync; never
  write it into the repo. `gg jira token` prints how, with the link to
  the token page of the Jira in `jira.jsonc`. The sync works with Jira
  Data Center and Server
- Write the Jira name of each person into `team/people.md`, as the field
  `Jira`, see the [PM repo guide](pm-repo-guide.md#know-the-team). The sync
  turns the lead of an epic or a ticket into the assignee of the issue
  and back by it
- Create `jira.jsonc` at the root of the repo:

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

- `baseUrl`, `project` — the Jira server and the project key
- `issueTypes` — the issue type of an epic and of a ticket
- `label` — marks the issues of this repo; usually the name of the repo
- `language` — the language copy whose text goes to Jira; default the
  first folder in `pm`
- `sprint` — the ID of the sprint a ticket goes into while it is in no
  active or future sprint, see [Know the sprints](#know-the-sprints);
  `null` for none
- `board` — the ID of the agile board whose sprints the tickets name, see
  [Know the sprints](#know-the-sprints); without it, the sprint of a
  ticket is not sent
- `done` — the status values of a finished epic or ticket; such a file
  without Jira key stays out of the sync
- `repoUrl`, `repoBranch` — where the links in Jira lead: Azure DevOps or
  GitHub
- `fields` — the IDs of the custom fields: the acceptance criteria, the
  sprint, the epic name Jira wants for a new epic, the epic link of a
  ticket and the estimate; `null` leaves one out. Without a field for
  the acceptance criteria they go into the description
- `sections` — the section names in the language of `language`: the
  status table, the acceptance criteria, the section that names the epic
  of a ticket, and the sections that make up the description of an epic
  and of a ticket, in this order
- `statusFields` — the field names of the status table
- `statuses` — the Jira status for each status of an epic or a ticket.
  Where Jira offers no direct transition, give the path, e.g.
  `["In Progress", "Done"]`. Give every status a path, so an epic whose
  tickets are all done is closed in Jira too
- `footer` — the last line of the description; `{link}` is the link to
  the file
- Read the IDs from Jira, through a Jira connection such as the Atlassian
  MCP server or the REST API: `/rest/api/2/field` lists the fields, among
  them `Epic Name` and `Epic Link`,
  `/rest/api/2/issue/createmeta/<project>/issuetypes` the issue types and
  their fields; the ID of the board is in its URL (`rapidView=313`),
  `/rest/agile/1.0/board/<board>/sprint` lists its sprints with their
  IDs

## @issue Know what a file becomes in Jira

| Epic or ticket | Jira |
| --- | --- |
| Title, prefix included | Summary; for an epic also the epic name |
| The sections of `sections.epic` or `sections.ticket` | Description, in wiki markup, one heading per section |
| Acceptance criteria | Their own field; checkboxes become `☐` and `☑` |
| The epic under `Contributes to` of a ticket | The epic link of the issue |
| Lead | Assignee, by the Jira names of `team/people.md` |
| Status | Jira status, along the path of `statuses` |
| Estimate | The field `fields.estimate`, if set, e.g. Story Points |
| Sprint of a ticket, before the first comma | The sprint of the board `board` with that name, if active or future |
| The file | A remote link to the file, and the footer |
| What was synced | An invisible issue property `pmRepo` with the path and hashes of both sides |

- Links in the text lead to the files of the repo
- The status table, the DoR and every section not named in `sections`
  stay in the repo
- Jira keeps the sprint of a ticket that names none, see
  [Know the sprints](#know-the-sprints)

## @states Read the states

`gg jira status` lists every epic and ticket and changes nothing:

- `new in repo` — the file has no Jira number yet
- `changed in repo` — the file changed since the last sync
- `changed in Jira` — the issue changed since the last sync
- `conflict` — both changed
- `not linked yet` — the file names a Jira number, but the sync has
  never written that issue
- `new in Jira` — an issue with the label of the repo that has no file
- `missing in Jira` — the file names an issue that does not exist
- `in sync` — nothing to do
- An issue whose type does not match, e.g. a former story that is now an
  epic, is shown with both types; move it to the right type in Jira
  before it can be pushed

## @run Run a sync

`/gg-epic` runs these steps; the coding agent runs them whenever it
created or changed epics or tickets and the user wants them in Jira:

1. Bring every epic in step with its tickets: its estimate and its
   status, in every language copy, see the
   [PM repo guide](pm-repo-guide.md#keep-each-epic-in-step-with-its-tickets)
2. Offer epics for the tickets that have none; the Product Owner
   accepts, changes or rejects each proposal, see the
   [PM repo guide](pm-repo-guide.md#derive-the-epics-from-the-tickets)
3. `gg jira status` — see where each epic and ticket stands
4. `gg jira pull` — see what changed in Jira: the changed fields, and the
   description and the acceptance criteria as Markdown drafts.
   `pull --write` takes over the sprint and the lead into every language
   copy
5. Work every other change from Jira into the file, in every language
   copy; write a file for each issue that is new in Jira, named
   `<key>-<title>.md` in lower case, with the key in the field `Jira`:
   an epic into `epics`, everything else into `tickets`
6. `gg jira push <files>` — see what would go to Jira: the files of
   steps 1, 2 and 5 and the ones the agent created or changed. Get the
   approval as [Let the coding agent trigger the sync](#let-the-coding-agent-trigger-the-sync)
   says
7. `gg jira push <files> --resolved <file> --write` — send the approved
   files; `--resolved` names each file whose Jira changes were worked in
   in step 5. Epics go before tickets, so a new ticket gets the key of
   its new epic
8. Commit the changed files like every other change of the repo

- The token never appears in the output, the repo or the commit
- Without a token, or with one Jira rejects, every `gg jira` command
  prints how to set it up
- A file that changed in Jira is not pushed without `--resolved`, so no
  change made in Jira is lost

## @numbers Give a new epic or ticket its Jira number

- A new epic or ticket has a preliminary number, e.g. `004`
- The first push creates the issue and replaces the number with the Jira
  key: in the file name of every language copy, `<key>-<title>.md` in
  lower case, `<date>-<key>-<title>.md` for a ticket named by its date,
  in the title line, in the field `Jira` as a link to the issue, and in
  every link and index row that points to the file
- Epics and tickets are numbered apart: the Jira key replaces only the
  number of the file that is pushed

## @conflicts Resolve a conflict

- A conflict means the file and the issue both changed since the last
  sync. The sync decides nothing: it shows both
- Read the changes of `pull`, compare them with the file and ask the
  user which wins, point by point; for an epic the Product Owner decides
- Write the result into every language copy, then push the file with
  `--resolved`; Jira then holds the merged version
- A status changed by hand in Jira is a conflict too: the status comes
  from the repo

## @limits Know the limits

- Jira Cloud is not supported: it needs an e-mail address and an API
  token instead of a personal access token
- Text typed in Jira often arrives as HTML; `pull` turns it into a
  Markdown draft that needs a read before it goes into the file
- The sync creates no sprints; it assigns tickets only to an active or
  future sprint of `board` or to the sprint of `jira.jsonc`
- An epic or ticket of an older quarter is not synced: only the current
  quarter counts
