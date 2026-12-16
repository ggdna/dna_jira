# Jira

A project management repo with this layer brings its plan to Jira; the
rules are in `doc/en/guides/jira-sync-guide.md` and
`doc/en/guides/jira-export-guide.md`.

- A repo with `jira.jsonc` syncs its epics and tickets with Jira. Nothing
  syncs by itself: you trigger every sync with `gg jira`; `/gg-jira`
  runs the whole round
- Only what is on the main branch goes to Jira, the branch `repoBranch`
  of `jira.jsonc` names, by default `main`: `gg jira push` refuses on
  another branch and for files with uncommitted changes
- As soon as a new or changed ticket is merged into the main branch,
  push it in the same go, without being asked again:
  `gg jira push <files>` shows the dry run, `--write` sends it. Then
  commit the files renamed to their Jira key on the main branch, the
  way the repo commits; where the main branch only takes pull requests,
  through a pull request right away. `--all` only when the user asks for it and
  agreed to its dry run
- Developers sync their tickets too. A new epic or a changed epic text
  goes to Jira only with the approval of the project management; for a
  developer, push an epic only when its sole changes are the estimate,
  the status and the rows of its section `Tickets`
- After a ticket with code was published and set to done, push it: the
  push closes the issue in Jira, and its epic follows once all its
  tickets are done
- The row `Labels` is synced in both directions; a label that is new
  from Jira also goes into `labels.md` of every language. Always pull
  before a push with `--resolved`: the push would remove a label that
  exists only in Jira
- Without `JIRA_TOKEN`, or when Jira rejects it, run `gg jira token` by
  yourself and show its guide to the developer; never ask for the token
  in the chat and never print it. Go on once it is set
- When the user wants the changes from Jira, offer `/gg-jira`. Never
  export tickets as CSV in such a repo
- The sprint a ticket names in its field `Sprint` is set in Jira when it
  exists there and is active or future; a ticket without one, or with a
  placeholder, stays in its planned sprint or goes into the sprint of
  `jira.jsonc`. A ticket whose field `Sprint` says `Backlog` is in no
  sprint in Jira: the push takes it out of a sprint it is in and never
  puts it into the sprint of `jira.jsonc`; `backlog` in `jira.jsonc`
  lists the words, default `Backlog`. Never create a sprint: report one
  that does not exist. Epics are in no sprint
- A repo without `jira.jsonc`: when the user wants tickets in Jira or
  plans the next sprint of a person, offer `/gg-jira-export`; when they
  want epics and tickets synced, set up `jira.jsonc` with them as the
  Jira sync guide says
