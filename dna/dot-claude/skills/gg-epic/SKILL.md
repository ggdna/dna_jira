---
name: gg-epic
description: Keeps the epics and tickets of the PM repo in step with each other and with Jira - takes the estimate and status of each epic from its tickets, proposes epics for tickets that have none, then syncs the epics and tickets the agent names with Jira in both directions - shows what is new or changed on each side, works the Jira changes into every language copy, lets the user approve what goes to Jira, then pushes it with gg jira. Use when the user says "/gg-epic", "Sync Jira", wants epics or tickets in Jira, wants to bring Jira changes into the repo, or wants epics derived from the tickets.
---

# /gg-epic

Read [jira-sync-guide.md](../../../doc/en/guides/jira-sync-guide.md) and
the sections "Derive the epics from the tickets" and "Keep each epic in
step with its tickets" of
[pm-repo-guide.md](../../../doc/en/guides/pm-repo-guide.md), and work by
them.

## @important Important

- Epics and tickets go to Jira; finished ones that are not in Jira yet
  stay out
- You trigger the sync: push the files by name, `--all` only when the
  user asks for it; always the dry run first
- Never estimate an epic and never set its status by hand: both follow
  its tickets, every run, without being asked
- The Product Owner writes the epics: propose them from the tickets, one
  at a time, and write only what they accepted; a new epic reaches Jira
  only with their approval
- The push sets the sprint a ticket names in its field `Sprint` when it
  exists in Jira and is active or future; a ticket without one, or with
  a placeholder, stays in its planned sprint or goes into the sprint of
  `jira.jsonc`. Never create a sprint: report one the push notes as
  closed or missing to the user. Epics are in no sprint
- `gg jira` needs gg; without it, point the user to the install guide
- Without `jira.jsonc`, set it up with the user first, as the guide says;
  read the IDs from a Jira connection if one is available, else ask
- Without `JIRA_TOKEN`, or when Jira rejects it, run `gg jira token` and
  show its guide; never ask for the token in the chat and never print it

## @steps Steps

1. Bring every epic of the current quarter in step with its tickets:
   the estimate is the sum of its tickets, the status follows them once
   one has started. Write it into every language copy and show what
   changed, epic by epic
2. List the open tickets no epic links. If there are any, propose epics
   for them and ask the user about each proposal: accept, change or
   reject; an epic should fit into one sprint where possible, propose a
   split otherwise. Write the accepted ones in every language with a
   preliminary number
3. Run `gg jira status` and show the list
4. Run `gg jira pull`. Show the changes from Jira; with the user's consent
   run `gg jira pull --write` to take over sprint and lead
5. Work every other change from Jira into the file, in every language
   copy: turn the Markdown drafts of `pull` into its sections, links to
   repo files back into relative links. On a conflict, ask the user point
   by point which side wins. For an issue that is new in Jira, write a
   file in every language, named `<key>-<title>.md`: an epic into
   `epics`, anything else into `tickets`
6. Run `gg jira push <files>` with the files of steps 1, 2 and 5 and the
   epics and tickets you created or changed, and show what would go to
   Jira. Ask the user to approve it, file by file; a file whose only
   change is the estimate or status of step 1 goes without asking
7. Run `gg jira push <files> --resolved <file> --write` with the approved
   files, and `--resolved` for each file of step 5
8. Run `gg jira status` again; every approved file is `in sync`. Commit
   the changes the way the repo commits
