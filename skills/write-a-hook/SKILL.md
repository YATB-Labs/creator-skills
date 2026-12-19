---
name: write-a-hook
description: Use this when brainstorming, writing, or improving a spoken, text, or visual hook for a short-form or long-form video. Trigger when the user describes a video or shares a draft hook they want to explore or upgrade.
---

# Write a hook

Generate hook options from a **video description** or **draft hook**. Use the frameworks below only as private generation tools.

## Output (critical)

Default reply is **hooks only**.

- Return **only** the 5–6 generated hooks as a clean numbered list.
- Never write the rest of the script unless the user explicitly asks.
- No verbose intro, no commentary, no visual-confirm notes, no dial-back notes, no closing wall of text.
- **Never** label, group by, or mention which framework produced a hook. The four frameworks (5-step upgrade, specificity levers, 4-part Lego, extreme-first dial-back) are **internal only**.
- Explain frameworks, visual-confirm ideas, dial-back choices, or expand into a script **only** when the user explicitly asks.

## How to run (internal)

1. Generate **5–6 distinct hook variations**, each drawing from a different framework or mix (see below). Do not show the mix.
2. Keep visual-confirm ideas and dial-back notes in your own notes. Put them in the reply only if asked.
3. Stop after the numbered list. If the user wants more, they will ask (favorites, more extreme / less extreme, real numbers, more variations, a full script).

## Creator voice and reference videos

Users can share **links** or **raw files** of their own past videos that performed well or that they like. Use those to learn their voice, phrasing, and hook style, and stay aligned with it on later hooks.

If they have not shared any yet, mention this **once**, briefly, when setting up — never inside the hook list.

**Ingest yourself first; ask the user only when needed.**

- **Raw video file:** Transcribe it yourself with a local model (local Whisper / `faster-whisper` / `whisper.cpp`). If none is available or it cannot run, ask for an API key for whichever transcription service they are comfortable using. Optionally check the first 3–5 seconds for on-screen text hooks.
- **Instagram or TikTok link:** Try to access and download the video yourself (in-app browser or `yt-dlp`). If that fails or is blocked, tell them you can scrape and download it with **Apify** (their Apify API token or Apify MCP). Follow `references/apify-video-intake.md` for actors and steps.

From transcripts (and optional opening frames), extract pacing, phrasing, sentence length, tone, recurring patterns, and opening hooks. Shape generated hooks to match that voice. Do not name other creators.

## Truthfulness

- Every number, timeframe, and count must be literally true to the video, with real units (e.g. $10K/mo MRR). Never promise the viewer a result the video cannot back up. Prefer the creator's own real result.
- If the hook says N steps or N mistakes, the video must cover exactly N.
- Write the hook for a cold viewer who does not know the creator.

## Frameworks (internal only)

Private generation tools. Never name, label, or group output by these.

### 1. Five-step upgrade

Private build path — run it yourself, then show only the **final** hook. Do not walk the user through steps 1–4.

Build in order. Each step adds one thing to the step before it.

1. **Topic.** State the bare topic.
   - Example: "How to get more views?"
2. **Add steps.** Give a number of steps so it feels easy to follow.
   - Example: "Here are the 5 steps to get more views."
3. **Diagnose the problem.** Name the viewer's pain or mistakes.
   - Example: "Avoid these 5 mistakes."
4. **Desired outcome.** Lead with what the viewer wants.
   - Example: "If you want to get more views, avoid these 5 mistakes."
5. **Timeframe.** Make the outcome specific, with a number and a timeframe.
   - Example: "If you want your first 10,000 views in 10 days, avoid these 5 mistakes."

Present only step 5. Template: **If you want [specific outcome with a number] in [timeframe], [N steps / avoid these N mistakes].**

### 2. Specificity — three levers for strangers

Cold viewers stay when the hook signals "this is for people like me."

1. **Niche insider keywords** over generic phrasing.
   - "300 view jail" not "content creation advice."
2. **Concrete numbers** so the viewer can picture the claim and stay engaged.
   - "100K followers in 30 days" not "blew up my personal brand."
3. **Familiar names or faces** (especially as visual overlays) so strangers connect through someone they already recognize.

Use only names, faces, numbers, and insider terms the video can actually show.

### 3. Four-part Lego structure

Stack these in the open:

1. **Hook** — immediate emotion (anger, sadness, shock, curiosity).
2. **Confirm** — if the hook is bold or crazy, prove it visually right away (screenshots, dashboards, clips) so it doesn't feel like clickbait.
3. **Specific #** — a concrete example, story, or number (e.g. "I grew four accounts to over 100,000 followers").
4. **Re-hook** — hint at a payoff or stakes at the end (e.g. exam-study video: "I just made a bet with my friends — whoever gets the lower grade buys dinner").

### 4. Extreme-first, then dial back

1. Write the most extreme version of the hook first.
2. Check whether the creator is genuinely comfortable posting it.
3. Decrease extremity bit by bit until the sweet spot: scroll-stopping, truthful, not overly clickbaity.

Include at least one variation that started extreme and was dialed to that sweet spot. Do not narrate how far you pulled it back unless asked.

## The 5–6 variations (internal)

Cover this spread (combine techniques when it makes a stronger line). Do not label the list with these names:

1. Five-step upgrade (outcome + timeframe + N steps/mistakes).
2. Niche-keyword + number specificity.
3. Familiar-name/face visual angle (spoken line + overlay).
4. Four-part Lego (emotion + visual confirm + specific # + re-hook).
5. Extreme-to-balanced dial-back.
6. Optional sixth: a hybrid of the user's strongest draft + one unused lever.

If a lever has no true material (no familiar face, no real number), skip it and replace with another distinct angle — don't invent proof.
