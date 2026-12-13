# Jira

A project management repo with this layer brings its plan to Jira; the
rules are in `doc/en/guides/jira-sync-guide.md` and
`doc/en/guides/jira-export-guide.md`.

- A repo with `jira.jsonc` syncs its user stories with Jira: only stories
  go to Jira, tickets stay in the repo. When the user wants stories in
  Jira or the changes from Jira, offer `/gg-story`, and never export
  tickets there
- A repo without `jira.jsonc`: when the user wants tickets in Jira or
  plans the next sprint of a person, offer `/gg-jira-export`; when they
  want the stories synced, set up `jira.jsonc` with them as the Jira sync
  guide says
