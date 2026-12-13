## @tools Sync the stories with Jira

- Only user stories go to Jira; tickets stay in the repo, and a story
  links its tickets
- `jira.jsonc` at the root of the repo holds the settings of the sync;
  only a repo that has it syncs its stories
- The [Jira sync guide](jira-sync-guide.md) says how,
  `/gg-story` runs it: it brings the estimate and status of every story
  in step with its tickets, offers stories for the tickets that have
  none, shows what is new or changed on each side, works the Jira changes
  into the stories, lets the Product Owner approve
  what goes to Jira and pushes it with `gg jira push`
- The Product Owner or the project lead runs the sync, never a
  developer
- A new story reaches Jira only when the Product Owner approves it in
  the sync
- A story that is in Jira and whose only change is its estimate or
  status goes to Jira without asking: `gg jira push` moves the issue
  along the statuses of `jira.jsonc`, so a story whose tickets are all
  done is closed in Jira too. Give every story status a path in
  `statuses` there
- A new story gets the key Jira gives it in its file name, its title
  line and every link to it
- A repo without `jira.jsonc` may export tickets instead: the next
  tickets of one person as a CSV file Jira imports,
  `pm/<lang>/<quarter>/exports/<yyyy>-<mm>-<dd>-<name>-sprint.csv`. The
  [Jira export guide](jira-export-guide.md) says how, `/gg-jira-export`
  runs it: it matches the open tickets without a Jira key to the person
  by their areas, fills one sprint by the estimates and writes the file
- The person is assigned at export time only, never in the ticket file
- Translate the exports too: the summaries and descriptions, never the
  header row, the keys, the IDs or the names, so Jira imports each of them
- A repo that syncs its stories exports no tickets: only stories go to
  Jira
