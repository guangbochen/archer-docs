# Archer User Documentation

[简体中文](README.md) · **English**

This repository contains the Simplified Chinese user guide for Archer, an AI assistant for manufacturing teams. Archer helps you organize shift handover notes, summarize spreadsheets, and draft reports. The guide covers the desktop app and the team web app.

## Start reading

- The [documentation home](docs/index.md) helps you find a guide by task.
- [Using Archer for the first time](docs/quickstart.md) walks you through opening a session and sending your first message.
- The [shift handover tutorial](docs/tutorials/shift-handover.md) shows how to upload a sample file and check the results.
- See [troubleshooting](docs/troubleshooting.md) for sign-in, model, and attachment problems.

## Preview locally

The site uses MkDocs Material. Install Python 3.11 or newer and `uv`, then run this command from the repository root. [uv installation guide](https://docs.astral.sh/uv/getting-started/installation/)

```sh
uv run --locked mkdocs serve --dev-addr 127.0.0.1:8001
```

The preview refreshes when you edit a Markdown file. [Open the local preview](http://127.0.0.1:8001/)

## Build the site

```sh
uv run --locked mkdocs build --strict
```

The strict build checks internal links and heading anchors, then writes the static files to `site/`.

## Maintain the documentation

1. Create or edit Markdown pages in the appropriate section of [`docs/`](docs/). Use lowercase English filenames with hyphens. Organize screenshots by topic under `docs/assets/`.
2. Add new pages to `nav` in [`mkdocs.yml`](mkdocs.yml). Use relative paths to `.md` files for internal links.
3. Use the reader’s task as the title. Explain where to start, what to click, and how to confirm it worked. Check the interface labels against the target Archer version, then run the strict build.
