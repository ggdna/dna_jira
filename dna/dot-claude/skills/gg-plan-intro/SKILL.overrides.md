## @tools Bring the plan to Jira

- `/gg-story` — in a repo with `jira.jsonc` it also syncs the stories
  with Jira in both directions, with `gg jira`; the Product Owner or the
  project lead runs it
- `/gg-jira-export` — exports the next tickets of one person, one
  sprint's worth, as a CSV file for Jira

Name one of them as the next step when:

- The repo has `jira.jsonc` and stories that are new or changed, or the
  user wants the changes from Jira → `/gg-story`
- Planned tickets without a Jira key, the team works in Jira, and the
  repo has no `jira.jsonc` → `/gg-jira-export`
