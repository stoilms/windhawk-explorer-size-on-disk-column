# Repository Rules

## Windhawk Gallery Fork (`stoilms/windhawk-mods`)
- Keep `main` on `stoilms/windhawk-mods` as a pure mirror of `ramensoftware/windhawk-mods:main` (`0 ahead, 0 behind`). Never commit directly to `main` on the fork.
- Before opening a gallery PR, sync `stoilms/windhawk-mods:main` to `ramensoftware/windhawk-mods:main` (fast-forward only, no merge commits) and create a dedicated feature branch off `main` (e.g. `explorer-size-on-disk-v0.8`).
- Delete the feature branch on `stoilms/windhawk-mods` once the upstream PR is merged.
- Keep GitHub Actions disabled on `stoilms/windhawk-mods` so upstream scheduled/deploy workflows do not run on the fork (upstream CI still runs on PRs to `ramensoftware/windhawk-mods`).
