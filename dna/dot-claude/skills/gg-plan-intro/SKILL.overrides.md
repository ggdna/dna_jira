## @tools Bring the plan to Jira

- `/gg-epic` — in a repo with `jira.jsonc` it also syncs the epics and
  tickets with Jira in both directions, with `gg jira`; the coding agent
  triggers it for the files it names
- `/gg-jira-export` — exports the next tickets of one person, one
  sprint's worth, as a CSV file for Jira, in a repo without `jira.jsonc`

Name one of them as the next step when:

- The repo has `jira.jsonc` and epics or tickets that are new or changed,
  or the user wants the changes from Jira → `/gg-epic`
- Planned tickets without a Jira key, the team works in Jira, and the
  repo has no `jira.jsonc` → `/gg-jira-export`
