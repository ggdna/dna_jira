# dna_jira

DNA layer: brings the plan of a project management repo to Jira. It sits on
top of [dna_plan](https://github.com/ggdna/dna_plan): every repo with
dna_plan writes its epics and tickets, only a repo with dna_jira syncs
them with Jira.

## What it ships

- `dna/doc/en/guides/jira-sync-guide.md` — how the epics and tickets are
  synced with Jira Data Center in both directions with `gg jira`: an epic
  becomes an issue of the type `Epic`, each of its tickets an issue linked
  to it; finished ones that are not in Jira yet stay out. Nothing syncs by
  itself: the coding agent pushes the files it names, `--all` only on
  request. A ticket goes into the sprint its file names when that sprint
  is active or future on the board `board`; one without a sprint stays in
  its planned sprint or goes into the sprint of `jira.jsonc`. The sync
  never creates sprints: one that does not exist is reported. The
  project's settings are
  in `jira.jsonc`, the token in `JIRA_TOKEN`; `gg jira token` tells how to
  set it up
- `dna/doc/en/guides/jira-export-guide.md` — how the next tickets of one
  person, one sprint's worth, are exported as a CSV file for Jira, in a
  repo that does not sync
- `/gg-epic` — replaces the one of dna_plan: it still takes the estimate
  and status of each epic from its tickets and proposes epics for tickets
  that have none, then syncs the epics and tickets with Jira
- `/gg-jira-export` — the CSV export
- `CLAUDE.md` — tells the AI to trigger the sync itself for the files it
  created or changed, and when to offer the export; it lands in the
  managed block of the project's `CLAUDE.md` after the one of dna_plan

Every file of `dna/doc/en/` also ships in German and Farsi, with the same
name: `dna/doc/de/guides/`, `dna/doc/fa/guides/`.

## Layers

Parent: `dna_plan`. The layer replaces sections of it, so it only makes
sense on top of it, and a repo that lists `dna_jira` gets `dna_plan` too:

| File of dna_plan                               | Tag      | Becomes                              |
| ---------------------------------------------- | -------- | ------------------------------------ |
| `dna/doc/<lang>/guides/pm-repo-guide.md`       | `@tools` | Sync the epics and tickets with Jira |
| `dna/dot-claude/skills/gg-plan-intro/SKILL.md` | `@tools` | Bring the plan to Jira               |
| `dna/dot-claude/skills/gg-epic/SKILL.md`       | the file | `/gg-epic` with the sync             |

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
