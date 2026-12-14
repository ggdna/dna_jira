# Jira

A project management repo with this layer brings its plan to Jira; the
rules are in `doc/en/guides/jira-sync-guide.md` and
`doc/en/guides/jira-export-guide.md`.

- A repo with `jira.jsonc` syncs its epics and tickets with Jira. Nothing
  syncs by itself: you trigger every sync with `gg jira`, for the files
  you just created or changed, `gg jira push <files>`; show the dry run
  first and send with `--write` once the user agreed. `--all` only when
  the user asks for it
- After you created or changed an epic or a ticket in such a repo, offer
  to send it to Jira; when the user wants the changes from Jira, offer
  `/gg-epic`. Never export tickets as CSV there
- The sprint a ticket names in its field `Sprint` is set in Jira when it
  exists there and is active or future; a ticket without one, or with a
  placeholder, stays in its planned sprint or goes into the sprint of
  `jira.jsonc`. Never create a sprint: report one that does not exist.
  Epics are in no sprint
- A repo without `jira.jsonc`: when the user wants tickets in Jira or
  plans the next sprint of a person, offer `/gg-jira-export`; when they
  want epics and tickets synced, set up `jira.jsonc` with them as the
  Jira sync guide says
