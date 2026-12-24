## First PMTiles Map

This repo's primary purpose is to write and publish the **First PMTiles Map** tutorial (a Sphinx site written in MyST Markdown).

The `src/` folder exists in support of that mission:

- It contains the working example map (`src/index.html`) that the tutorial teaches.
- It contains the demo artifacts (`src/ibtracs.pmtiles` and related data files) needed to run the map.
- It is deployed as a static demo site that the tutorial embeds (see the iframe in `docs/what-you-will-make.md`).

### Prerequisites

- `curl`
- `unzip`
- `gdal` (for `ogr2ogr`)
- `tippecanoe` (e.g., `brew install tippecanoe`)
- `node`/`npx` (for the local preview server)
- Python (used for Sphinx docs; CI installs Python 3.13)
- `uv` (used by the docs workflow to install/run Python dependencies)

### Local usage

**Authoring the tutorial (docs-first):**

- Edit pages under `docs/*.md` (the table of contents lives in `docs/index.md`).
- Local preview (requires Sphinx installed): `make -C docs html`
- Live reload (requires `sphinx-autobuild`): `make -C docs livehtml`

**Building/running the demo map (supports the tutorial):**

- `make` downloads the IBTrACS shapefile, converts to GeoJSON, and builds `src/ibtracs.pmtiles` using defaults in the [Makefile](Makefile).
- `make serve` runs `npx serve` from `src/` at `http://localhost:8000`.
- `make clean` removes extracted shapefile/GeoJSON artifacts; `make clobber` also deletes `src/ibtracs.pmtiles`.

### GitHub Pages

- Workflow: [.github/workflows/pages.yml](.github/workflows/pages.yml) runs on pushes to `main` (and manual triggers).
- Build behavior: the workflow does not run `make`; it simply uploads `src/` as the Pages artifact and deploys it.
- Published content: whatever is committed under `src/` (including `index.html` and `ibtracs.pmtiles`).

Because the tutorial embeds the demo site, changes to the tutorial that affect the demo should typically be paired with corresponding `src/` updates.

### Docs

**Docs are the product.** CI builds and deploys the tutorial separately from GitHub Pages.

- Source: `docs/*.md` with configuration in `docs/conf.py`
- Build (CI): [.github/workflows/docs.yaml](.github/workflows/docs.yaml) uses `uv sync` then runs `uv run sphinx-build -M html ./docs ./_build/`
- Deploy (CI): uploads the built HTML to S3 (see workflow for bucket/base-path secrets)

**Static assets (screenshots/videos):** put them in `docs/_static/` so Sphinx copies them into the built site.

- `docs/_static/screenshots/...`
- `docs/_static/videos/...`

When capturing browser screenshots for the tutorial, prefer writing outputs directly into those folders so embeds in `docs/*.md` can reference `_static/...` paths.

### Tutorial text and student code

Never change tutorial wording, the code samples students are meant to type, or
the commands the tutorial teaches, unless a tool change forces it. Ruff, ty and
the pre-commit hooks only look at the helper scripts and tests, not at
`docs/*.md`, `src/index.html` or the skill scripts under `.github/skills/`.

## Development Workflow

This repository follows the [python-open-source-template](https://github.com/palewire/python-open-source-template)
standards for tooling. It has no Python library of its own: the Python here is
the Sphinx site and a few helper scripts.

```sh
make bootstrap   # Install locked dependencies and link the agent skills
make check       # Fast, non-mutating lint, format, type and workflow checks
make verify      # Full local CI suite: checks, tests and a strict docs build
make docs-check  # Build the tutorial and fail on warnings
```

`make` with no arguments still builds the demo map's tiles, as described above.
Use `make fix` or `make hooks` only when changes to files are intended.

### Publishing

Pushes to `main` publish two things: the tutorial (`docs.yaml` uploads it to
S3) and the demo map (`pages.yml` uploads `src/` to GitHub Pages). Never
dispatch those workflows or merge to `main` without approval.

### Worktrees and parallel agents

Start new work from the remote copy of `main`, never from local `main`:

```sh
git fetch origin main
git worktree add -b my-branch ../first-pmtiles-map-my-branch origin/main
cd ../first-pmtiles-map-my-branch
make bootstrap
```

- Edit only the current checkout. Do not use `git stash`, `git reset` or
  `git clean` where another session may be working.
- After a pull request merges, remove its worktree and local branch
  (`make prune-worktrees` lists what is safe to remove).

### Lint and type suppressions

`make check` runs `scripts/check_suppression_inventory.py`, which fails when a
`# noqa`, `# ty: ignore[...]` or `# type: ignore` comment is added or removed
without updating `scripts/suppression_baseline.json`. Fix the code first; if a
suppression is truly needed, name the rule and the reason.

### Agent skills

Skills live in `.github/skills/<name>/SKILL.md` (`make link-skills` links
`.claude/skills` to them). Each needs front matter with `name` (the folder name)
and `description`. `code-review` and `work-safely` come from the template; the
screenshot and video skills are specific to this tutorial.

### Environment files

Never read, print or commit `.env` files or credentials.
