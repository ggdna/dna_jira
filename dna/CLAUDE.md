# Jira

A project management repo with this layer brings its plan to Jira; the
rules are in `doc/en/guides/jira-sync-guide.md` and
`doc/en/guides/jira-export-guide.md`.

- A repo with `jira.jsonc` syncs its epics and tickets with Jira. Nothing
  syncs by itself: you trigger every sync with `gg jira`; `/gg-jira`
  runs the whole round
- Epics and tickets go to Jira as soon as their branch is pushed: right
  after `gg do push`, or any other push of the branch, run
  `gg jira push <files>` for the epics and tickets you created or
  changed, show the dry run and send it with `--write`, without being
  asked again. `gg jira push` refuses while the branch is not pushed or
  the files are not committed. `--all` only when the user asks for it
  and agreed to its dry run
- Then commit the files renamed to their Jira key on the same branch,
  the way the repo commits, and push again; they reach the main branch
  with the ticket
- The links in Jira point to the main branch, the branch `repoBranch`
  of `jira.jsonc` names, by default `main`: they work once the ticket
  is merged
- Whenever you start working in a repo with `jira.jsonc`, run
  `gg jira status` first; push what is `new in repo` or
  `changed in repo` and committed and pushed, tickets without asking
  and epics as the next rule says, and tell the user what you sent.
  This catches what an earlier session or a publish left behind, e.g.
  a ticket set to done after its publish
- `gg jira status` shows an issue another branch created as
  `on a branch`; never write a file for it, it comes with its branch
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
