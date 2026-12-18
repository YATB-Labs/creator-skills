# yatb-stack

YATB (Your Average Tech Bro) public skills for Claude Code, Codex, ChatGPT, Cursor, agy, and Gemini CLI. One shared `skills/` folder plus thin per-host manifests; custom apps live in other repos and skills link out to them.

## Skills

- **write-a-hook** — brainstorm, write, or improve spoken, text, or visual hooks for short-form or long-form videos (five-step upgrade, specificity levers, Lego structure, extreme-to-balanced dial-back; 5–6 true-to-video variations).

## Install

**Claude Code** (verified against [Install plugins](https://code.claude.com/docs/en/plugins/install) and [Publish](https://code.claude.com/docs/en/plugins/publish)):

```bash
claude plugin marketplace add YATB-Labs/yatb-stack
claude plugin install yatb-stack@yatb-stack
```

In a session: `/plugin marketplace add YATB-Labs/yatb-stack`, then `/plugin install yatb-stack@yatb-stack`.

**Codex** (verified against [Package your plugin](https://developers.openai.com/plugins/build/plugins)):

```bash
codex plugin marketplace add YATB-Labs/yatb-stack
codex plugin add yatb-stack@yatb-stack
```

**Gemini CLI** (verified against [Extension reference](https://geminicli.com/docs/extensions/reference/)):

```bash
gemini extensions install https://github.com/YATB-Labs/yatb-stack
```

**agy** (verified against [Build plugins](https://antigravity.google/docs/build-plugins/) and [Plugins](https://antigravity.google/docs/plugins.md)):

```bash
agy plugin install https://github.com/YATB-Labs/yatb-stack
```

**Cursor / ChatGPT:** no public one-line CLI is documented. Cursor loads this repo as an [Agent Plugin](https://cursor.com/docs/plugins) (`plugin.json` at the root, skills under `skills/`). ChatGPT/Codex desktop: add the GitHub repo as a marketplace source (this repo’s `.agents/plugins/marketplace.json`).
