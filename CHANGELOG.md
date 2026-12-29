# Changelog

This file is published with a public repository.

It must never contain IP addresses, hostnames, MAC addresses, internal paths, usernames, email addresses, vault IDs, credentials, or pane IDs.

Detailed private notes may go into `CHANGELOG.private.md`. That file is gitignored in a public repository. Do not commit it.

Newest first.

The format is inspired by [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
Dates are Europe/Berlin, `YYYY-MM-DD`. This repository does not use Semantic Versioning.
Group bullets under the categories that apply: Added, Changed, Deprecated, Removed, Fixed, Security. Omit empty categories.


Use one heading per change: `## YYYY-MM-DD — title`. Under it, keep only the subsections that have items. End with a Why line.

## 2026-12-29 — Round 2: generated Role block, global hook migration, and agent-task form

### Added

- [`.github/ISSUE_TEMPLATE/agent-task.yml`](.github/ISSUE_TEMPLATE/agent-task.yml): structured `exec:` queue issue form.

### Changed

- [`AGENTS.md`](AGENTS.md): switched `## Role` + `### Routing` to generated markers sourced from `grok-bot-stack/docs/herdr-space-map.md`.

### Removed

- `.grok/config.toml`: superseded by the verified global `PreToolUse` hook (`~/.grok/hooks/pre-tool-guard.json` -> `grok-bot-stack/hooks/pre-tool-guard.sh`).

**Why:** Axel approved Round 2 of the agent setup unification on 2026-12-29.

## 2026-12-29 — Shared agent rulebook and permission guard

### Added

- [`.grok/config.toml`](.grok/config.toml): `[permission] deny` rules mirroring the shared hard limits (power actions, smart plugs, force-push, and reading `.env`).

### Changed

- [`AGENTS.md`](AGENTS.md): added `### Routing` under `## Role` with the network-reach split and link to [`grok-bot-stack/docs/agent-rules.md`](https://github.com/axelquack/grok-bot-stack/blob/master/docs/agent-rules.md).

**Why:** Axel approved unifying Grok Build, Grok Bot, and Herdr rules on 2026-12-29.

## 2026-11-24 - Changelog house style

### Changed

- Tightened the changelog header to the date-based Keep a Changelog 1.1.0 profile: Europe/Berlin dates, standard categories, and no Semantic Versioning.

**Why:** Axel approved this house style for the public, non-fork project repositories on 2026-11-24.

## 2026-11-14 — Documentation rule

### Changed

- AGENTS.md: the Documentation, commit & push section now says changes are documented in this repo's own files (not memory notes or chat), staged by explicit path, and that force-pushes need Axel.

**Why:** standing rule from Axel (2026-11-14) for every Grok Bot and Herdr agent.

## 2026-11-13 — Work tracking rule

### Changed

- AGENTS.md has a Work tracking section: open work goes on the owner's GitHub Project board, not into new TODO.md items.

**Why:** one board for all open work (Axel, 2026-11-13).

## 2026-11-13 — Pin GitHub Actions and add Dependabot

### Added

- `.github/dependabot.yml` checks the `github-actions` ecosystem weekly. No other ecosystem is listed.

### Changed

- `.github/workflows/gitleaks.yml` pins `actions/checkout` to `d23441a48e516b6c34aea4fa41551a30e30af803` (v6.1.0) and `gitleaks/gitleaks-action` to `e0c47f4f8be36e29cdc102c57e68cb5cbf0e8d1e` (v3.0.0).
- `SECURITY.md` records those pins and the weekly check.

### Security

- The workflow runs those action commits, so a moved tag does not change the job.

**Why:** A public workflow should run a known action commit, and a weekly check should propose the next release.

## 2026-11-13 — Public repo standard

### Added

- The repo-standard file set: `AGENTS.md` skeleton, `CLAUDE.md` symlink, `CHANGELOG.md`, `ROADMAP.md`, `TODO.md`, `BUGFIXES.md`, `SECURITY.md`, `justfile`, `just/dotfiles.just`, `.githooks/pre-commit`, `scripts/check-secrets.sh`, `scripts/lint.sh`, `scripts/docs-index.sh`, `scripts/repo-audit.sh`, `.gitleaks.toml`, `.github/workflows/gitleaks.yml`, and `.env.example` (names only; this repo has no settings).
- `docs/README.md` as the index. `docs/vi_nano_summary.md` stays in place. The editor limits are BF-001 and BF-002.
- Public gitignore rules so `HANDOFF.md` and `CHANGELOG.private.md` stay untracked. The existing `secrets/` ignore rule stays.

### Changed

- `LICENSE` is PolyForm Noncommercial 1.0.0. Versions published before this commit remain under CC0-1.0. Axel is the sole contributor.
- `README.md` follows the repo-standard layout and keeps the prompt, alias, wget, and install facts.
- `AGENTS.md` follows the skeleton. The Herdr agent line is Frida (Dotfiles) · ZimaOS shell dotfiles.
- `docs/vi_nano_summary.md` records the date 2025-04-03. There was no `CLAUDE.md`, `IDEAS.md`, `PLAN.md`, or `docs/roadmap.md` to merge.

### Security

- Branch protection on main (set by Shepherd on GitHub): pull request required (0 approvals, administrators included), force-push and deletion blocked. From now on changes reach the default branch through a pull request.
- `pre-commit` runs `scripts/check-secrets.sh --staged` after `just setup`.
- GitHub Actions runs gitleaks on push and pull_request.

**Why:** This public repository needs an explicit noncommercial license, a secret check, and a file map before further edits.

## 2026-11-12 — Documentation, commit, and push rule

### Added

- Standing rule in `AGENTS.md`: document changes, secret-check the staged diff, and commit only this agent's own work.

**Why:** Every agent working in this repo follows the same commit rule.

## 2025-04-08 — Editor note typo

### Fixed

- Typo in the vi and nano note. The editor limits are unchanged.

**Why:** The note should name the build system correctly.

## 2025-04-03 — Shell files published

### Added

- Interactive bash setup, a login script that sources it, and a wget rc.
- A README for the prompt, aliases, and wget settings.
- Notes on the vi and nano limits.
- CC0-1.0 license. Those published versions remain under CC0-1.0.

**Why:** Publish a shell setup for ZimaOS that does not need git on the machine.
