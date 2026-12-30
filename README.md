# AllieWays — Boilerplate & Workflows

Reusable repo templates, conventions, and CI/release workflows for **AllieWays** mods and tools.

> **Why `AllieWays-Boilerplate` (not `core`)?** `core` is reserved in case a shared runtime mod/framework ever ships that other AllieWays mods depend on.

## Contents

```text
AllieWays-Boilerplate/
├── templates/
│   ├── README.template.md     # Standard mod repository README
│   ├── CHANGELOG.template.md  # Keep a Changelog starter
│   └── .editorconfig          # Cross-editor formatting defaults
└── workflows/
    └── release-notes.yml      # Starter tag-triggered GitHub Release workflow
```

## Quick Start for a New Mod Repo

1. Copy `templates/README.template.md`, `templates/CHANGELOG.template.md`, and `templates/.editorconfig` into the new repo under `G:\Repositories\AllieWays\<RepoName>\`.
2. Fill in `{{MOD_NAME}}`, `{{GAME}}`, `{{REPO_SLUG}}`, and requirements.
3. Add a game-specific build/package workflow in `.github/workflows/` (and keep `release-notes.yml` or fold it into your build job).
4. Pair with Nexus BBCode from `AllieWays-Brand\nexus\`.

## Python Standard

AllieWays standardizes on **`uv`-managed Python 3.12**:
- Root pin: `G:\Repositories\AllieWays\.python-version` (`3.12`)
- Shared lightweight scripting venv: `G:\Repositories\AllieWays\.venv`
- Keep packaging/sidecar repos isolated in their own `.venv` (e.g. `FO4-Keybind-Studio\.venv`, `mo2-sidecar-venv`).

## Release Changelog Standard

Every AllieWays repository maintains a root `CHANGELOG.md` (Keep a Changelog + SemVer). Before pushing any `v*` release tag:
1. Move unreleased changes into a dated `[X.Y.Z] - YYYY-MM-DD` section (including any upgrade/breaking notes, e.g. renamed DLLs).
2. Mirror the release entry into the mod's Nexus BBCode in `AllieWays-Brand\nexus\mods\`.

