## @tools Sync the epics and tickets with Jira

- The epics and the tickets go to Jira; an epic is an issue of the type
  `Epic`, each of its tickets an issue linked to it. Finished ones go
  too and are closed there right away
- `jira.jsonc` at the root of the repo holds the settings of the sync;
  only a repo that has it syncs
- The [Jira sync guide](jira-sync-guide.md) says how. Nothing syncs by
  itself: the coding agent triggers every sync with `gg jira`;
  `/gg-jira` runs the whole round
- Epics and tickets go to Jira as soon as their branch is pushed, see
  [After a ticket is pushed](#after-a-ticket-is-pushed); `gg jira push`
  refuses while the branch is not pushed or the files are not committed.
  The links in Jira point to the main branch: they work once the ticket
  is merged
- Whenever the agent starts working in the repo, it runs
  `gg jira status` first, pushes what is new or changed in the repo and
  committed and pushed, and tells the user what it sent
- An issue `gg jira status` shows as `on a branch` was created by
  another branch: never write a file for it, it comes with its branch
- Developers sync their tickets too. A new epic or a changed epic text
  reaches Jira only when the project management approves it; the agent
  of a developer pushes an epic only when its sole changes are the
  estimate, the status and the rows of its section `Tickets`
- `gg jira push` moves the issue along the statuses of `jira.jsonc`: a
  ticket with code that was published and set to done is closed in Jira
  by its push, and so is an epic whose tickets are all done. Give every
  status a path in `statuses` there
- The row `Labels` is synced in both directions: the push sets the
  labels of the issue, a label set or removed in Jira comes back into
  the row and, when it is new, into `labels.md`. The label of the repo
  never appears in the row
- The estimate goes to the field `fields.estimate` of `jira.jsonc`,
  e.g. Story Points: one person day is one point
- Jira keys go to Jira as plain text, and sections that hold nothing or
  only a placeholder are left out of the description
- When `JIRA_TOKEN` is missing or rejected, the agent shows the guide
  of `gg jira token` by itself; it never asks for the token in the chat
- The sprint a ticket names in its field `Sprint` is set in Jira when it
  exists there and is active or future. A ticket without one, or with a
  placeholder, stays in its planned sprint or goes into the sprint of
  `sprint` in `jira.jsonc`. A ticket whose field says `Backlog` is in no
  sprint in Jira: the push takes it out of a sprint it is in and never
  puts it into the sprint of `sprint`; `backlog` in `jira.jsonc` lists
  the words, default `Backlog`. The sync never creates a sprint: one that
  does not exist is reported, not created. Epics are in no sprint
- A new epic or ticket gets the key Jira gives it in its file name, its
  title line and every link to it
- A repo without `jira.jsonc` may export tickets instead: the next
  tickets of one person as a CSV file Jira imports,
  `pm/<lang>/<quarter>/exports/<yyyy>-<mm>-<dd>-<name>-sprint.csv`. The
  [Jira export guide](jira-export-guide.md) says how, `/gg-jira-export`
  runs it: it matches the open tickets without a Jira key to the person
  by their areas, fills one sprint by the estimates and writes the file
- The person is assigned at export time only, never in the ticket file
- Translate the exports too: the summaries and descriptions, never the
  header row, the keys, the IDs or the names, so Jira imports each of them

## @pushed After a ticket is pushed

- Once the branch that holds a new or changed epic or ticket is pushed,
  with `gg do push` or any other push, the coding agent brings them to
  Jira in the same go, by name and without being asked again: it shows
  the dry run, `gg jira push <files>`, and sends it with `--write`
- A new epic or a changed epic text waits for the approval of the
  project management; `--all` only when the user asks for it
- Then it commits the files the push renamed to their Jira key on the
  same branch, the way the repo commits, and pushes the branch again;
  they reach the main branch with the ticket
- In a repo without `jira.jsonc` nothing follows the push
