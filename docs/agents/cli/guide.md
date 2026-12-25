# CLI Area Guide

- Treat `cli/` as both a human CLI and an agent surface: every command redesign should keep stdout machine-clean, move diagnostics to stderr, and add structured output, dry-run paths, and discoverable help before polishing text formatting.
- Keep the command tree narrow and noun-verb shaped: `catalog`, `install`, `remove`, `recommend`, `env`, `describe`, and `completions` are the stable top-level surfaces; mutations go through explicit `plan` and `apply` subcommands instead of one-shot write commands.
- Repo-local scope is anchored to the repo root only: use `<repo-root>/.claude/skills/` when that directory exists, fall back to `~/.claude/skills/` otherwise, and never walk past the repo boundary to reuse an unrelated ancestor `.claude/`.
- Preserve the agent surfaces as first-class behavior, not documentation sugar: `--json` must stay consistent across commands, `describe` is the machine-readable schema entry point, commands that emit shell code such as `completions` should reject explicit JSON requests, and install/remove must keep raw `--request` JSON validation aligned with the equivalent flag path.
- Field masks on wrapped result types must still expose nested skill fields directly, so selectors like `id,name,description` remain portable across `catalog list`, `catalog search`, and `recommend` without forcing callers to special-case wrapper JSON.
- Recommendation is a typed signal pipeline, not a flat token bag: keep `from-text` and `from-path` separate until scoring, preserve path evidence as typed language/config/doc/source signals with counts or confidence, and make exact typed matches outrank fragment matches so path analysis does not get swamped by short extension leakage.
- `from-path` must also respect the repo’s topical namespace layout: `domains/`, `languages/`, `organizations/`, `paradigms/`, and `specialists/` are meaningful, but the final author/org leaf under those trees is usually low-confidence path noise unless a config file or stronger topic signal reinforces it.
- When the repo itself documents its purpose clearly, treat that as first-class recommendation evidence: a bounded read of `README.md` and immediate CLI-facing docs should be able to reinforce `cli`, `automation`, `terminal`, and `agents` intent without reading deep prose or scanning the full tree.

---

*Written for [sammyjoyce/sk1llz](https://github.com/sammyjoyce/sk1llz), a modified copy of [copyleftdev/sk1llz](https://github.com/copyleftdev/sk1llz). Apache-2.0.*
