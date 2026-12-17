# Changelog

## 0.3.4 - 2026-12-17

### Added

- The section `@pushed` "After a ticket is pushed" of the PM repo guide
is replaced: push the new and changed epics and tickets to Jira, commit
the renamed files and push again
- The state `on a branch`: an issue another branch created. No file is
written for it; it comes with its branch

### Changed

- Epics and tickets go to Jira as soon as their branch is pushed, no
longer only from the main branch: right after `gg do push`, or any other
push of the branch, the coding agent runs `gg jira push <files>` for
what it created or changed. The files renamed to their Jira key are
committed on the same branch and pushed again; the links in Jira point
to the main branch and work once the ticket is merged
- Catch up at the start: whenever the agent starts working in a repo
with `jira.jsonc`, it runs `gg jira status` and pushes what is new or
changed in the repo and committed and pushed, e.g. a ticket set to done
after its publish

## 0.3.3 - 2026-12-16

### Changed

- Give the statuses of `statuses` in `jira.jsonc` by their IDs, with the
names as comments: Jira translates status names per user, so a path of
names works only for users with the same language;
`/rest/api/2/project/<project>/statuses` lists the IDs. `issueTypes`
may hold IDs too

## 0.3.2 - 2026-12-16

### Added

- Describe `Backlog` as a value of the field `Sprint`: such a ticket is in
no sprint in Jira, the push takes it out of a sprint it is in and never
puts it into the sprint of `sprint`; `backlog` in `jira.jsonc` lists the
words, default `Backlog`

## 0.3.1 - 2026-12-16

- Finished epics and tickets go to Jira too and are closed there; the
state `closed` of a file that is done and closed in Jira is described

## 0.3.0 - 2026-12-15

### Added

- Sync the row `Labels` with Jira in both directions: `statusFields.labels`
in `jira.jsonc`, the section `@labels` of the Jira sync guide; a label
that is new in Jira also lands in `labels.md`
- `placeholders` in `jira.jsonc`: sections and list groups that hold
nothing or only a placeholder are left out of the description
- Close the issue in Jira when a ticket with code was published and set
to done; its epic follows once all its tickets are done

### Changed

- Rename the sync skill to `/gg-jira`; `/gg-epic` of dna_plan is no
longer replaced, `/gg-jira` calls on its rules to bring the epics in step
- Push a new or changed ticket right after it is merged into the main
branch, without asking again; only the main branch syncs, and the files
renamed to their Jira key are committed there
- Developers sync their tickets too; a new epic or a changed epic text
needs the project management, a developer's agent pushes an epic only
for its estimate, its status and the rows of its section `Tickets`
- Show the guide of `gg jira token` to the developer when `JIRA_TOKEN` is
missing or rejected, and go on once it is set
- Write Jira keys as plain text in what goes to Jira; say that checkboxes
stay `☐` and `☑` because Jira Data Center has no native checklists
- Say that the estimate goes to `fields.estimate`, one person day being
one point

## 0.2.1 - 2026-12-14

### Changed

- Send the sprint a ticket names to Jira when it is active or future on
the board `board` of `jira.jsonc`; report a closed or unknown sprint,
never create one

## 0.2.0 - 2026-12-14

- Sync the epics and tickets of a project management repo with Jira and
export its tickets as a CSV file for the Jira import, on top of
dna_plan: the Jira sync and export guides, `/gg-epic` with the sync and
`/gg-jira-export`
