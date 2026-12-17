# dna_jira

DNA layer: brings the plan of a project management repo to Jira. It sits on
top of [dna_plan](https://github.com/ggdna/dna_plan): every repo with
dna_plan writes its epics and tickets, only a repo with dna_jira syncs
them with Jira.

## What it ships

- `dna/doc/en/guides/jira-sync-guide.md` — how the epics and tickets are
  synced with Jira Data Center in both directions with `gg jira`: an epic
  becomes an issue of the type `Epic`, each of its tickets an issue linked
  to it; finished ones go too and are closed there. Nothing syncs by
  itself: the coding agent pushes a new or changed epic or ticket as
  soon as its branch is pushed, without being asked again, `--all` only
  on request; the files renamed to their Jira key are committed on the
  same branch and pushed again, the links in Jira point to the main
  branch. An issue another branch created shows as `on a branch` and
  gets no file. Developers sync their
  tickets, a new epic or a changed epic text needs the project
  management. The row `Labels` is synced in both directions, the
  estimate goes to `fields.estimate`, a ticket set to done after its
  publish is closed in Jira. Jira keys go as plain text, sections that
  hold nothing are left out. A ticket goes into the sprint its file
  names when that sprint
  is active or future on the board `board`; one without a sprint stays in
  its planned sprint or goes into the sprint of `jira.jsonc`; one whose
  field `Sprint` says `Backlog` is in no sprint. The sync never creates
  sprints: one that does not exist is reported. The
  project's settings are
  in `jira.jsonc`, the statuses there by their IDs, because Jira
  translates their names per user, the token in `JIRA_TOKEN`;
  `gg jira token` tells how to set it up
- `dna/doc/en/guides/jira-export-guide.md` — how the next tickets of one
  person, one sprint's worth, are exported as a CSV file for Jira, in a
  repo that does not sync
- `/gg-jira` — runs the round with Jira: brings the epics in step by
  the rules of dna_plan's `/gg-epic`, pulls, works in the changes and
  pushes
- `/gg-jira-export` — the CSV export
- `CLAUDE.md` — tells the AI to trigger the sync itself as soon as the
  branch of a ticket is pushed, to run `gg jira status` whenever it
  starts working in the repo and push what was left behind, to show
  the token guide when the token
  is missing, and when to offer the export; it lands in the
  managed block of the project's `CLAUDE.md` after the one of dna_plan

Every file of `dna/doc/en/` also ships in German and Farsi, with the same
name: `dna/doc/de/guides/`, `dna/doc/fa/guides/`.

## Layers

Parent: `dna_plan`. The layer replaces sections of it, so it only makes
sense on top of it, and a repo that lists `dna_jira` gets `dna_plan` too:

| File of dna_plan                               | Tag       | Becomes                              |
| ---------------------------------------------- | --------- | ------------------------------------ |
| `dna/doc/<lang>/guides/pm-repo-guide.md`       | `@tools`  | Sync the epics and tickets with Jira |
| `dna/doc/<lang>/guides/pm-repo-guide.md`       | `@pushed` | After a ticket is pushed             |
| `dna/dot-claude/skills/gg-plan-intro/SKILL.md` | `@tools`  | Bring the plan to Jira               |

`@pushed` says to push the new and changed epics and tickets to Jira as
soon as their branch is pushed, to commit the files renamed to their
Jira key and to push again.

`/gg-epic` of dna_plan is no longer replaced: it keeps the epics in step
with their tickets and proposes epics. The sync is the new skill
`dna/dot-claude/skills/gg-jira/SKILL.md`, `/gg-jira`.

## Usage

```jsonc
// dna/_dna.json of a project management repo
{
  "version": 1,
  "layers": ["dna_jira"],
}
```

Then create `jira.jsonc` as the Jira sync guide says.

## Variables

- `dnaCopyrightHolder` — the name in the license header of every file

## Development

The `dna/` folder is hand-authored source and is never generated. The repo
instantiates its own DNA — run `dart test` after changes; commit first, a
file the DNA would overwrite must not carry uncommitted work.
