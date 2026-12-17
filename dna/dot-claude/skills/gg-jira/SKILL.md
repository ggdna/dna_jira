---
name: gg-jira
description: Syncs the epics and tickets of the PM repo with Jira in both directions - brings the epics in step with their tickets, shows what is new or changed on each side, works the Jira changes into every language copy, then pushes the committed and pushed files with gg jira - tickets without asking again, epics with the approval of the project management. Use when the user says "/gg-jira", "Sync Jira", wants epics or tickets in Jira, wants to bring Jira changes into the repo, right after the branch of a new or changed epic or ticket was pushed, or when starting to work in a PM repo that has jira.jsonc.
---

# /gg-jira

Read [jira-sync-guide.md](../../../doc/en/guides/jira-sync-guide.md) and
work by it. For step 1 follow the rules of `/gg-epic`: the section "Keep
each epic in step with its tickets" of
[pm-repo-guide.md](../../../doc/en/guides/pm-repo-guide.md).

## @important Important

- Epics and tickets go to Jira, finished ones too: their push creates
  and closes the issue. A file that is done and closed in Jira is
  `closed` and has left the sync
- What is committed and pushed syncs: `gg jira push` refuses while the
  branch is not pushed, i.e. has no upstream or commits its upstream
  does not have, and for files with uncommitted changes. Commit and
  push first. The main branch, the branch `repoBranch` of `jira.jsonc`
  names, by default `main`, needs no upstream
- You trigger the sync: right after `gg do push`, or any other push of
  the branch, push the epics and tickets you created or changed by
  name, without being asked again; show the dry run, then send it.
  `--all` only when the user asks for it and agreed to its dry run
- Whenever you start working in a PM repo that has `jira.jsonc`, run
  `gg jira status` first; push what is `new in repo` or
  `changed in repo` and committed and pushed, tickets without asking
  and epics as the next rule says, and tell the user what you sent.
  This catches what an earlier session or a publish left behind, e.g.
  a ticket set to done after its publish
- The links in Jira point to the main branch: they work once the ticket
  is merged
- An issue `gg jira status` shows as `on a branch` was created by
  another branch. Never write a file for it: it comes with its branch
- Developers sync their tickets too. A new epic or a changed epic text
  goes only with the approval of the project management, the Product
  Owner or the project lead; for a developer, push an epic only when
  its sole changes are the estimate, the status and the rows of its
  section `Tickets`
- Never estimate an epic and never set its status by hand, and propose
  no epics here: that is `/gg-epic`
- The row `Labels` is synced in both directions; the label of the repo
  never appears in it. Give a label that is new from Jira its line in
  `labels.md` of every language
- Always pull before a push with `--resolved`: the push sets the labels
  of the issue to the row and would remove a label that exists only in
  Jira
- The push sets the sprint a ticket names in its field `Sprint` when it
  exists in Jira and is active or future; a ticket without one, or with
  a placeholder, stays in its planned sprint or goes into the sprint of
  `jira.jsonc`. A ticket whose field `Sprint` says `Backlog` is in no
  sprint in Jira: the push takes it out of a sprint it is in and never
  puts it into the sprint of `jira.jsonc`; `backlog` in `jira.jsonc`
  lists the words, default `Backlog`. Never create a sprint: report one
  the push notes as closed or missing to the user. Epics are in no sprint
- `gg jira` needs gg; without it, point the user to the install guide
- Without `jira.jsonc`, set it up with the user first, as the guide says;
  read the IDs from a Jira connection if one is available, else ask
- Without `JIRA_TOKEN`, or when Jira rejects it, run `gg jira token` by
  yourself and show its guide to the developer; never ask for the token
  in the chat and never print it. Go on once it is set

## @steps Steps

1. Bring every epic of the current quarter in step with its tickets, as
   step 1 of `/gg-epic` says. Show what changed, epic by epic
2. Run `gg jira status` and show the list
3. Run `gg jira pull`. Show the changes from Jira; with the user's consent
   run `gg jira pull --write` to take over sprint, lead and labels
4. Work every other change from Jira into the file, in every language
   copy: turn the Markdown drafts of `pull` into its sections, links to
   repo files back into relative links. On a conflict, ask the user point
   by point which side wins. For an issue that is `new in Jira`, write
   a file in every language, named `<key>-<title>.md`: an epic into
   `epics`, anything else into `tickets`. Write none for an issue that
   is `on a branch`
5. Commit what steps 1, 3 and 4 changed, the way the repo commits, and
   push the branch
6. Run `gg jira push <files>` with the files of steps 1, 3 and 4 and the
   epics and tickets you created or changed, and show what would go to
   Jira. Tickets go without asking again, and so does an epic whose
   only changes are those of step 1; leave out a new
   epic or a changed epic text until the project management approved it
7. Run `gg jira push <files> --resolved <file> --write`, with
   `--resolved` for each file of steps 3 and 4
8. Run `gg jira status` again; every file you sent is `in sync`. Commit
   the files the push renamed to their Jira key on the same branch, the
   way the repo commits, and push the branch again; they reach the main
   branch with the ticket. Uncommitted or not pushed, they cannot be
   pushed to Jira again
