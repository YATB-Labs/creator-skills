# Creator Skills

YATB (Your Average Tech Bro) public skills for Claude Code, Codex, ChatGPT, Cursor, agy, and Gemini CLI. One shared `skills/` folder plus thin per-host manifests; custom apps live in other repos and skills link out to them.

## Skills

- **write-a-hook** — generate 5–6 true-to-video hook lines (hooks only by default). Optional: match the creator's voice from their own past videos (local transcription, or Apify for TikTok/Instagram when direct download fails).

## Install

**Claude Code** (verified against [Install plugins](https://code.claude.com/docs/en/plugins/install) and [Publish](https://code.claude.com/docs/en/plugins/publish)):

```bash
claude plugin marketplace add YATB-Labs/creator-skills
claude plugin install creator-skills@creator-skills
```

In a session: `/plugin marketplace add YATB-Labs/creator-skills`, then `/plugin install creator-skills@creator-skills`.

**Codex** (verified against [Package your plugin](https://developers.openai.com/plugins/build/plugins)):

```bash
codex plugin marketplace add YATB-Labs/creator-skills
codex plugin add creator-skills@creator-skills
```

**Gemini CLI** (verified against [Extension reference](https://geminicli.com/docs/extensions/reference/)):

```bash
gemini extensions install https://github.com/YATB-Labs/creator-skills
```

**agy** (verified against [Build plugins](https://antigravity.google/docs/build-plugins/) and [Plugins](https://antigravity.google/docs/plugins.md)):

```bash
agy plugin install https://github.com/YATB-Labs/creator-skills
```

**Cursor / ChatGPT:** no public one-line CLI is documented. Cursor loads this repo as an [Agent Plugin](https://cursor.com/docs/plugins) (`plugin.json` at the root, skills under `skills/`). ChatGPT/Codex desktop: add the GitHub repo as a marketplace source (this repo’s `.agents/plugins/marketplace.json`).
