# Example

`dna_jira` is a DNA layer: it ships the Jira sync and export guides and the
skills `/gg-story` and `/gg-jira-export`, no code. Declare it as a dev
dependency and instantiate it once:

```bash
dart pub add dev:dna_jira     # Dart projects
pnpm add -D @ggdna/dna-jira   # TypeScript projects
gg dna init
gg dna build
```

The placed test instantiates the layer on every test run.
