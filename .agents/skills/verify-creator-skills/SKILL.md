---
name: verify-creator-skills
description: Validate creator-skills plugin manifests and test-install the plugin in host CLIs.
---

# Verify creator-skills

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
4. Confirm a case-insensitive search for the former plugin slug (`yatb` + `-stack`) returns zero matches.
5. If Claude Code is installed: `claude plugin validate .` and `claude plugin validate --strict .`
6. If Gemini CLI is installed: `gemini extensions validate .`
7. If agy is installed: `agy plugin validate .` (add `--strict` if the CLI supports it)

## Test-install

Prefer a local path so you are testing this checkout, not a stale GitHub clone.

- Claude Code: `claude plugin marketplace add ./` then `claude plugin install creator-skills@creator-skills`. Confirm `write-a-hook` is listed (`claude plugin list` or session `/plugin`). Confirm `claude plugin details creator-skills` (or equivalent) shows `creator-skills` `0.4.0`.
- Codex: `codex plugin marketplace add ./` then `codex plugin add creator-skills@creator-skills` (or `codex plugin list`). Confirm the skill directory is present.
- Gemini CLI: `gemini extensions link . --consent` or `gemini extensions install . --consent`. Then `gemini extensions list` and confirm `creator-skills` `0.4.0` plus `skills/write-a-hook`.
- agy: `agy plugin install .` then `agy plugin list`.

Record the exact commands and output in the PR under **Proof it works**. Mark hosts as verified only when a CLI actually listed the skill. Documented-only hosts stay documented-only.
