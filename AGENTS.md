# Agent Instructions

This project uses **sd** (seeds) for issue tracking. Run `sd prime` to get started.

## Quick Reference

```bash
sd ready              # Find available work
sd show <id>          # View issue details
sd update <id> --status in_progress  # Claim work
sd close <id>         # Complete work
sd sync               # Sync with git
```

## Terrarium Domain

Terrarium is the **seeds graph analysis tool** for the `os-eco` stack.

- **Graph:** Visualizes issue dependency trees, cycles, and relationships.
- **Triage:** Graph algorithm ranking (PageRank, betweenness, critical path) to find optimal next tasks.

## Agent Guidelines

- **Git-native:** Code must be diffable and mergeable.
- **Strict Mode:** Adhere to the strict TypeScript conventions in `CLAUDE.md`.

## Agent skills

### Issue tracker

Issues, specs, and plans are tracked git-natively in Seeds (`sd`, `.seeds/`), analyzed and prioritized across dependency graphs with Terrarium (`tr` / `terrarium`), and paired with Mulch (`ml`, `.mulch/`) for structured expertise, decisions, and outcomes. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role triage label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) applied via `sd label` and ranked with `tr triage` / `tr priority`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout (`GLOSSARY.md` + `docs/adr/` at the repo root), paired with Mulch (`ml prime` / `ml query` / `ml record`) for structured conventions and decisions. See `docs/agents/domain.md`.
