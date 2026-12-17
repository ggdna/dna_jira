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
- Finished tickets and epics go to Jira too: the push creates the issue
  and closes it right away. A finished ticket goes into no sprint, unless
  its file names one that is active or future
- A ticket or epic that is done in the repo and closed in Jira has left
  the sync: Jira may make a closed issue read-only
- They go as soon as their branch is pushed, not only once it is
  merged: what is committed and pushed goes to Jira, see
  [Let the coding agent trigger the sync](#let-the-coding-agent-trigger-the-sync)
- Each issue carries the label of the repo, which tells the sync which
  issues belong to it, and the labels of its file, see
  [Know the labels](#know-the-labels)
- The text that goes to Jira comes from one language copy, set in
  `jira.jsonc`; the other copies follow by translation
- The estimate and the status of an epic come from its tickets: the
  estimate is their sum, and the epic is done once all its tickets are
  done. Each sync brings them in step first, so Jira follows the tickets
  without anyone moving the epic by hand
- Issues made in Jira come into the repo too: the sync lists them, and
  they get a file in every language. An issue another branch created is
  none of them, see [Read the states](#read-the-states)

## @trigger Let the coding agent trigger the sync

- Nothing syncs by itself: the coding agent triggers every sync with the
  commands of `gg jira`, when the work calls for it
- Epics and tickets go to Jira as soon as their branch is pushed: right
  after `gg do push`, or any other push of the branch, the agent runs
  `gg jira push <files>` for the epics and tickets it created or
  changed, by name and without being asked again: it shows the dry run
  and sends it with `--write`
- `gg jira push` refuses while the branch is not pushed, i.e. has no
  upstream or commits its upstream does not have, and for files with
  uncommitted changes. The main branch, the branch `repoBranch` of
  `jira.jsonc` names, by default `main`, needs no upstream
- Then the agent commits the files the push renamed to their Jira key
  on the same branch, the way the repo commits, and pushes the branch
  again; they reach the main branch with the ticket, see
  [Give a new epic or ticket its Jira number](#give-a-new-epic-or-ticket-its-jira-number)
- The links in Jira point to the main branch, `repoBranch`: they work
  once the ticket is merged
- `gg jira status` shows an issue another branch created as
  `on a branch`. Never write a file for it: it comes with its branch
- Whenever the agent starts working in a PM repo that has `jira.jsonc`,
  it runs `gg jira status` first and pushes what is `new in repo` or
  `changed in repo` and committed and pushed: tickets without asking,
  epics as the rule below says. It tells the user what it sent. This
  catches what an earlier session or a publish left behind, e.g. a
  ticket set to done after its publish
- Developers sync too, not only the project management: the agent of
  every developer pushes the tickets it created or changed
- Epics are created and changed by the project management only: a new
  epic or a changed epic text reaches Jira only when the project
  management approves it. The agent of a developer pushes an epic only
  when its sole changes are the estimate, the status and the rows of
  its section `Tickets`, which it takes from its tickets
- A ticket with code that was published and set to done, see the
  [PM repo guide](pm-repo-guide.md#finish-a-ticket), is pushed like
  every changed ticket: the push closes the issue in Jira. Its epic
  follows once all its tickets are done
- `--all`, every file that is new or changed, only when the user asks
  for it, and sent only once the user agreed to its dry run
- When `JIRA_TOKEN` is missing or Jira rejects it, the agent runs
  `gg jira token` by itself and shows its guide to the developer. It
  never asks for the token in the chat and never prints it, and goes on
  once the token is set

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
- A ticket whose field `Sprint` says `Backlog` — in any case, before the
  first comma — is in no sprint in Jira: the push looks up no sprint,
  never puts the ticket into the sprint of `sprint`, and takes it out of
  an active or future sprint it is in, noting `moved to the backlog`.
  `backlog` in `jira.jsonc` lists the words that mean the backlog,
  default `Backlog`
- Without `board` the sprint a ticket names is not sent; the push notes
  it
- A sprint changed in Jira is a change in Jira: `pull --write` takes its
  name into the ticket, and the file is pushed with `--resolved`. When
  Jira took a ticket that names a sprint out of its sprint,
  `pull --write` writes `Backlog` into the field
- The dry run of `push` shows a ticket whose sprint changes as
  `(sprint A → B)`, and one it would take out of its sprint as
  `(sprint A → Backlog)`
- Epics are in no sprint

## @labels Know the labels

- The row `Labels` of the status table is synced in both directions;
  `statusFields.labels` names the row, by default `Labels`
- Each push sets the labels of the issue to the labels of the row, plus
  the label of the repo. The label of the repo, `label` in `jira.jsonc`,
  marks the issues of the repo and never appears in the row
- A label set or removed in Jira is a change in Jira: `pull --write`
  takes it into the row of every language copy and, when it is new,
  into `labels.md` of every language. Give a new label its line there;
  the file is pushed with `--resolved`
- Always pull before a push with `--resolved`: the push sets the labels
  of the issue to the row and would remove a label that exists only in
  Jira
- A label holds no spaces in Jira: write it in lower case with hyphens,
  as the [PM repo guide](pm-repo-guide.md#group-tickets-by-labels) says
- `current-sprint` and `next-sprint` are labels like every other one:
  the sprint of a ticket comes from its field `Sprint`, see
  [Know the sprints](#know-the-sprints)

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

- `baseUrl`, `project` — the Jira server and the project key
- `issueTypes` — the issue type of an epic and of a ticket, by its name
  or by its ID
- `label` — marks the issues of this repo; usually the name of the repo
- `language` — the language copy whose text goes to Jira; default the
  first folder in `pm`
- `sprint` — the ID of the sprint a ticket goes into while it is in no
  active or future sprint, see [Know the sprints](#know-the-sprints);
  `null` for none
- `board` — the ID of the agile board whose sprints the tickets name, see
  [Know the sprints](#know-the-sprints); without it, the sprint of a
  ticket is not sent
- `backlog` — the words in the field `Sprint` that mean "in no sprint",
  see [Know the sprints](#know-the-sprints); default `["Backlog"]`
- `done` — the status values of a finished epic or ticket; such a file
  whose issue has reached the last status of its path in `statuses` is
  `closed` and leaves the sync
- `repoUrl`, `repoBranch` — where the links in Jira lead: Azure DevOps or
  GitHub. `repoBranch` is the main branch, by default `main`: the links
  lead there for a ticket pushed from another branch too
- `fields` — the IDs of the custom fields: the acceptance criteria, the
  sprint, the epic name Jira wants for a new epic, the epic link of a
  ticket and the estimate; `null` leaves one out. Without a field for
  the acceptance criteria they go into the description
- `fields.estimate` — the field the estimate goes to as a number, e.g.
  Story Points: one person day is one point
- `sections` — the section names in the language of `language`: the
  status table, the acceptance criteria, the section that names the epic
  of a ticket, and the sections that make up the description of an epic
  and of a ticket, in this order
- `statusFields` — the field names of the status table; `labels` is
  the row of the labels, by default `Labels`, see
  [Know the labels](#know-the-labels)
- `statuses` — the Jira status for each status of an epic or a ticket.
  Give the statuses by their IDs, with the name as a comment: Jira
  translates the names of the statuses into the language of each user,
  so a path of names works only for users with the same language; the
  IDs are the same for everyone. Where Jira offers no direct
  transition, give the path, e.g. `["3", "10211"]`. Give every status a
  path, so an epic whose tickets are all done is closed in Jira too
- `placeholders` — the texts that stand for nothing: a section or a
  list group that holds only one of them is left out of the
  description. The default covers the usual German and English ones
  already, `Bisher keine zugeordnet`, `None assigned yet`, `offen`,
  `open`, `-`, `n. n.` and the like; set the key only for other
  wordings
- `footer` — the last line of the description; `{link}` is the link to
  the file
- Read the IDs from Jira, through a Jira connection such as the Atlassian
  MCP server or the REST API: `/rest/api/2/field` lists the fields, among
  them `Epic Name` and `Epic Link`,
  `/rest/api/2/issue/createmeta/<project>/issuetypes` the issue types and
  their fields, `/rest/api/2/project/<project>/statuses` the statuses of
  each issue type with their IDs; the ID of the board is in its URL (`rapidView=313`),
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
| Estimate | The field `fields.estimate`, if set, e.g. Story Points: one person day is one point |
| Labels | The labels of the issue, next to the label of the repo; a label changed in Jira comes back with `pull --write` |
| Sprint of a ticket, before the first comma | The sprint of the board `board` with that name, if active or future |
| The file | A remote link to the file, and the footer |
| What was synced | An invisible issue property `pmRepo` with the path, the branch of the push and the hashes of both sides |

- Links in the text lead to the files of the repo
- A Jira key is written as plain text, e.g. `ABC-123`, never as a link:
  Jira links it itself
- A section or a list group that holds nothing, or only a placeholder
  of `placeholders`, is left out of the description
- Checkboxes stay the characters `☐` and `☑`, in the description too,
  see [Know the limits](#know-the-limits)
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
- `on a branch` — an issue with the label of the repo whose file is on
  another branch: a push from that branch created it, and `status` names
  the branch. It is no new issue: never write a file for it, it comes
  with its branch
- `missing in Jira` — the file names an issue that does not exist
- `in sync` — nothing to do
- `closed` — the file is done and the issue has reached its last status:
  it has left the sync, `pull` does not list it and `push` does not send
  it
- An issue whose type does not match, e.g. a former story that is now an
  epic, is shown with both types; move it to the right type in Jira
  before it can be pushed

## @run Run a sync

`/gg-jira` runs these steps on the main branch or on a pushed branch of
the repo; the coding agent runs them whenever a branch with a new or
changed epic or ticket was pushed, and when the user wants the changes
from Jira:

1. Bring every epic in step with its tickets: its estimate, its status
   and the rows of its section `Tickets`, in every language copy, as
   `/gg-epic` does, see the
   [PM repo guide](pm-repo-guide.md#keep-each-epic-in-step-with-its-tickets)
2. `gg jira status` — see where each epic and ticket stands
3. `gg jira pull` — see what changed in Jira: the changed fields, and the
   description and the acceptance criteria as Markdown drafts.
   `pull --write` takes over the sprint, the lead and the labels into
   every language copy
4. Work every other change from Jira into the file, in every language
   copy; write a file for each issue that is `new in Jira`, named
   `<key>-<title>.md` in lower case, with the key in the field `Jira`:
   an epic into `epics`, everything else into `tickets`. Write none for
   an issue that is `on a branch`
5. Commit what steps 1, 3 and 4 changed, the way the repo commits, and
   push the branch: `gg jira push` refuses files with uncommitted
   changes and a branch that is not pushed
6. `gg jira push <files>` — see what would go to Jira: the files of
   steps 1, 3 and 4 and the ones the agent created or changed. Tickets
   go without asking again; a new epic or a changed epic text waits for
   the project management, see
   [Let the coding agent trigger the sync](#let-the-coding-agent-trigger-the-sync)
7. `gg jira push <files> --resolved <file> --write` — send the files;
   `--resolved` names each file whose Jira changes were worked in in
   steps 3 and 4, never a file that was not pulled first. Epics go
   before tickets, so a new ticket gets the key of its new epic
8. Commit the files the push renamed or changed on the same branch,
   the way the repo commits, and push the branch again

- The token never appears in the output, the repo or the commit
- Without a token, or with one Jira rejects, every `gg jira` command
  prints how to set it up; the agent shows that guide to the developer
  by itself and goes on once the token is set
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
- After `push --write` the renamed files are uncommitted: commit them
  on the same branch the way the repo commits and push the branch
  again; they reach the main branch with the ticket. Uncommitted or not
  pushed, they cannot be pushed to Jira again

## @conflicts Resolve a conflict

- A conflict means the file and the issue both changed since the last
  sync. The sync decides nothing: it shows both
- Read the changes of `pull`, compare them with the file and ask the
  user which wins, point by point; for an epic the project management
  decides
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
- Checkboxes reach Jira as the characters `☐` and `☑`, not as a
  checklist to tick: Jira Data Center has no native checklists without
  a plugin
- A branch that is not pushed is not synced, nor is a file with
  uncommitted changes
- The links in Jira point to the main branch: the link of a ticket
  pushed from another branch leads nowhere until that branch is merged
