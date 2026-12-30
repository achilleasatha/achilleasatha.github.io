# achilleasatha.github.io

Personal site of Achilleas Athanasiou Fragkoulis, served at <https://achilleas-athanasiou-fragkoulis.is-a.dev>.

Built with Jekyll on the [al-folio](https://github.com/alshedivat/al-folio) v1.2 theme. Theme reference docs are in [`docs/`](docs/).

## Local development

```bash
docker compose up   # http://localhost:8080
```

## Theme upgrades

Theme code ships as pinned `al_*` gems. To upgrade, bump the versions in `Gemfile` to match the target al-folio release, then run:

```bash
bundle exec al-folio upgrade audit
```

The `upgrade-check` workflow runs the same audit in CI.
