## @tools Sync the epics and tickets with Jira

- The epics and the tickets go to Jira; an epic is an issue of the type
  `Epic`, each of its tickets an issue linked to it. Finished ones that
  are not in Jira yet stay out
- `jira.jsonc` at the root of the repo holds the settings of the sync;
  only a repo that has it syncs
- The [Jira sync guide](jira-sync-guide.md) says how. Nothing syncs by
  itself: the coding agent triggers every sync with `gg jira`, for the
  files it just created or changed, and sends them once the user agreed;
  `/gg-epic` runs the whole round
- A new epic reaches Jira only when the Product Owner approves it
- An epic or ticket that is in Jira and whose only change is its estimate
  or status goes to Jira without asking: `gg jira push` moves the issue
  along the statuses of `jira.jsonc`, so an epic whose tickets are all
  done is closed in Jira too. Give every status a path in `statuses`
  there
- The sprint a ticket names in its field `Sprint` is set in Jira when it
  exists there and is active or future. A ticket without one, or with a
  placeholder, stays in its planned sprint or goes into the sprint of
  `sprint` in `jira.jsonc`. The sync never creates a sprint: one that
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
