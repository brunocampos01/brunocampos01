# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex and others) when working with code in this repository.

## Repository Purpose

This is Bruno Campos's GitHub profile repository (`brunocampos01/brunocampos01`). It contains only a `README.md` rendered as the GitHub profile page and an `images/` folder with icons referenced in the README.

There is no build system, test suite, or application code. There are no commands to run.

## Structure

- `README.md` — GitHub profile page written in HTML-flavored Markdown. Uses `<details>`/`<summary>` collapsible sections to organize project categories (Academic, DevOps, Data Engineering, Data Science).
- `images/` — PNG icons referenced inline in the README.

## Working with This Repo

- All content changes are edits to `README.md`.
- Reference images with relative paths (e.g., `images/icon_docker.png`), never `github.com/.../blob/...` URLs. Every `<img>` needs an `alt`.
- Icons are single-color PNGs in the accent green `#79ff97` (transparent background), so they stay visible in both GitHub light and dark themes. Section icons are 24px; footer icons are 48px shown at `width="30"`.
- Profile cards use `github-profile-summary-cards.vercel.app` with `theme=nord_dark`.
- Project entries follow a two-column table (`Project` | `Stats`): left column is a bold linked project name, right column has two `img.shields.io` badges (stars and top language) with `style=flat&color=79ff97&labelColor=151515`.
- Keep the HTML valid: every `<tr>`/`<a>` closed, no empty rows, no CSS written as attributes.
- `.claude/settings.local.json` is machine-local and git-ignored; do not commit it.
