---
name: verify-yatb-stack
description: Validate yatb-stack plugin manifests and test-install the plugin in host CLIs.
---

# Verify yatb-stack

Run from the repository root. This skill is for maintainers, not a shipped plugin skill.

## Manifests

1. Confirm JSON files parse:
   - `.claude-plugin/plugin.json`
   - `.claude-plugin/marketplace.json`
   - `plugin.json`
   - `.agents/plugins/marketplace.json`
   - `gemini-extension.json`
2. Confirm `plugin.json` `$schema` is `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json` and `name` is kebab-case.
3. Confirm `skills/write-a-hook/SKILL.md` frontmatter `name` is `write-a-hook`.
4. If Claude Code is installed: `claude plugin validate .` and `claude plugin validate --strict .`
5. If Gemini CLI is installed: `gemini extensions validate .`
6. If agy is installed: `agy plugin validate .` (add `--strict` if the CLI supports it)

## Test-install

Prefer a local path so you are testing this checkout, not a stale GitHub clone.

- Claude Code: `claude plugin marketplace add ./` then `claude plugin install yatb-stack@yatb-stack`. Confirm `write-a-hook` is listed (`claude plugin list` or session `/plugin`).
- Codex: `codex plugin marketplace add ./` then `codex plugin add yatb-stack@yatb-stack` (or `codex plugin list`). Confirm the skill directory is present.
- Gemini CLI: `gemini extensions link .` or `gemini extensions install . --consent`. Then `gemini extensions list` and confirm `yatb-stack` plus `skills/write-a-hook`.
- agy: `agy plugin install .` then `agy plugin list`.

Record the exact commands and output in the PR under **Proof it works**. Mark hosts as verified only when a CLI actually listed the skill. Documented-only hosts stay documented-only.
