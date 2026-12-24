# Upgrading fxtr and behaviors

Use this workflow for either package. The plugin and Python packages ship independently.
Use the installed packages' release notes to decide which migrations apply to the project.

## Identify the upgrade

Before changing dependencies, record the `version` in each `uv.lock` package block named
`fxtr` or `behaviors`. The ranges in `pyproject.toml` can cover several releases.

If you are diagnosing a break after an upgrade, start with `git diff HEAD -- uv.lock`.
For a committed upgrade, read the lockfile at the commit before the upgrade. Skip the
dependency update below if the project has already upgraded.

When the user requests an upgrade of both packages, update them together so uv can
resolve behaviors' fxtr constraint. For a single package, use only its flag.

```bash
uv sync --upgrade-package fxtr --upgrade-package behaviors
```

## Apply the migrations

Compare the old and new versions of both packages in `uv.lock`. For each one that
changed, even as a dependency, pass its **previous** version to
[`fxtr changelog`](references/reference/cli.mdx#release-notes). For example,
if the project started with fxtr 0.4.0a0 and behaviors 0.0.1a10, run

```bash
uv run fxtr changelog --since 0.4.0a0
uv run fxtr changelog --package behaviors --since 0.0.1a10
```

If you cannot recover a previous version, omit `--since`. For older installations,
use the public changelogs linked in the CLI reference. Read the complete sections
through the installed version. Work from oldest to newest. Search the project's code
for affected APIs and apply the relevant migrations.

If the project vendors renderer packages and fxtr changed, or the viewer reports a
view API mismatch, [refresh the renderer package](references/reference/renderers.mdx#refreshing-the-renderer-package).
Check the notes from `uv run fxtr views vendor` too. The vendored copy can be older
than the version in the previous lockfile. Apply any additional renderer migrations
before rebuilding.

## Verify and report

Run the affected tests. If you changed renderers, check them on a job in the viewer
when possible. Review the lockfile and vendored changes with the source changes.
Report the previous and installed versions, the migrations you applied, and what you
verified. Flag any unknown starting version or check you could not run.
