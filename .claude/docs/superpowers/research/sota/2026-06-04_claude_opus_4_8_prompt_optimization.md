<!-- SPDX-License-Identifier: MIT -->
---
name: SOTA 2026-06-04 — Claude Opus 4.8 particularities for prompt optimization (Genesis launch prompt + promptor skill)
description: |
  Deep research on Claude Opus 4.8 (released 2026-05-28, model ID claude-opus-4-8)
  particularities that matter for writing/optimizing the Genesis project-launch
  system prompt and the `promptor` skill template — so bootstrapped projects use
  the latest Opus at full power. Includes a recurring model-update-check discipline.
type: sota
created: 2026-06-04
expires_at: 2026-06-11
model_floor: claude-opus-4-8
supersedes_target: promptor skill (references Opus 4.7) + any launch prompt pinned to 4.7
---

# SOTA — Claude Opus 4.8 prompt optimization, June 2026

## Why this exists

The Genesis bootstrap launches projects whose sessions run on Claude. The
`promptor` skill (the production system-prompt generator) and any
project-launch prompt must target the **latest Opus** to use it at full power.
As of 2026-06-04 the latest is **Opus 4.8** (released 2026-05-28, just 41 days
after 4.7), but the `promptor` skill still advertises "Opus 4.7 1M". This file
captures 4.8's particularities and the recurring discipline to keep prompts
current.

## The model

| Field | Value |
|---|---|
| API model ID | `claude-opus-4-8` |
| Released | 2026-05-28 |
| Context window | 1M default (Claude API / Bedrock / Vertex; 200k on MS Foundry) |
| Max output tokens | 128k |
| Thinking | **adaptive only** — `thinking: {type:"adaptive"}`; budgets removed |
| Effort levels | `low → medium → high → xhigh → max`, **default `high`** all surfaces |
| Sampling | `temperature` / `top_p` / `top_k` non-default → **400 error** (steer via prompt) |
| Prompt cache min | **1,024 tokens** (lower than 4.7) |
| Fast mode | `speed:"fast"` research preview, up to 2.5× output tok/s, premium price |

## 4.8 behavioral particularities (the levers that matter for prompts)

1. **Adaptive thinking, per-turn.** Thinking is OFF unless `thinking:{type:"adaptive"}`. When on, the model decides per turn whether to reason → fewer wasted tokens than 4.7 at the same effort. Triggering is **steerable** — if it over-thinks under a big system prompt, add a line telling it when to think vs respond directly.

2. **Effort is THE primary lever — more than any prior Opus.** Guidance:
   - **`xhigh`** = best for most **coding / agentic** use cases.
   - **`high`** = minimum for intelligence-sensitive work (the default).
   - `medium`/`low` = cost/latency, risk of under-thinking on complex tasks.
   - `max` = intelligence-demanding, but can overthink + hit context → sometimes worse than `xhigh`.
   - At `max`/`xhigh`, set a **large max output budget (start 64k)** so it has room to think + act across subagents/tools.

3. **More literal instruction-following** (esp. at lower effort). It does NOT silently generalize from one item to another, nor infer unrequested work. → **State scope explicitly**: "Apply to every section, not just the first." Upside: precision, predictable pipelines, structured extraction.

4. **Favors reasoning over tool calls.** Better results usually, but if you want more tool use, **raise effort** (`high`/`xhigh`) and/or **explicitly describe when/how/why** to use each tool.

5. **Verbosity is self-calibrated** to task complexity (short on lookups, long on open-ended). If you need a fixed style, tune the prompt — **positive examples of the desired concision beat negative "don't" instructions.**

6. **Better tool triggering, long-context, compaction recovery** vs 4.7; reaches better benchmarks with ~15% fewer turns and ~35% fewer output tokens/task.

7. **Spawns fewer subagents by default** — steerable: give explicit guidance on when fan-out is desirable (e.g. "fan out across items / multiple files; don't spawn for work you can do in one response").

8. **Higher-quality interim progress updates** natively → remove old scaffolding like "summarize every 3 tool calls".

9. **Direct, opinionated prose**, minimal validation-phrasing, sparing emoji. Re-evaluate voice prompts; add a warmth instruction if your product needs it.

10. **Mid-conversation system messages** (`role:"system"` after a user turn) — update instructions late in a long run WITHOUT restating the full system prompt → **preserves prompt-cache hits**. No beta header.

11. **Strong design house-style** (cream `#F4F1EA`, serif display, terracotta accent) — great for editorial/hospitality, wrong for dashboards/fintech/enterprise. Override by specifying a **concrete alternative palette/typography**, or ask it to propose 4 directions first. Generic "don't use cream" just shifts to another fixed palette.

12. **Code review**: 4.8 follows "only high-severity / be conservative" more faithfully → apparent recall drop is a harness effect. For coverage, instruct "report everything incl. low-confidence; a later step filters."

## General principles (carried, still load-bearing)

- Be clear, direct, explicit; request "above and beyond" if you want it.
- Add the *why* behind an instruction — the model generalizes from rationale.
- Few-shot examples are the most reliable steering lever (format/tone/structure).
- Sequential numbered steps when order/completeness matters.
- XML-tag structure for sections (`<frontend_aesthetics>…`).
- Golden rule: if a low-context colleague would be confused by the prompt, so will Claude.

## Translation → Genesis launch prompt + `promptor` skill rules

For the Genesis project-launch system prompt and the `promptor` template:

1. **Model floor = `claude-opus-4-8`** (bump from 4.7). State the exact model ID.
2. **Default effort `high`; recommend `xhigh` for coding/agentic launch tasks**; document the `low→max` ladder + the "raise effort before prompting around shallow reasoning" rule.
3. **No `budget_tokens`, no `temperature/top_p/top_k`** in any emitted inference-param block — adaptive thinking + effort only. (The promptor's "inference params" output section must drop these for 4.8.)
4. **State scope explicitly** in generated prompts (literalism).
5. **Tool-use section**: describe when/how/why per tool; note effort raises tool usage.
6. **Cache-friendliness**: structure for the 1,024-tok min + mention mid-conversation system messages for long agentic loops.
7. **Set max output ≥64k** for high-autonomy launch tasks.
8. **Voice**: if the project wants warmth, add it explicitly (4.8 is direct by default).

## Recurring model-update-check discipline (operator request 2026-06-04)

> "demande un travail régulier de check d'updates et des particularités des
> nouveaux modèles pour pouvoir les utiliser à leur pleine puissance"

Proposed cadence + trigger (to be anchored as a Layer 0 routine / scheduled check):

- **Cadence**: monthly, OR on any "new Claude model" signal. (Empirical note: 4.8 shipped 41 days after 4.7 — the cadence is fast; monthly is the floor.)
- **Sources (primary first)**:
  - `https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-<ver>`
  - `https://platform.claude.com/docs/en/about-claude/models/overview`
  - Prompting best practices: `…/docs/build-with-claude/prompt-engineering/claude-4-best-practices`
  - Migration guide: `…/about-claude/models/migration-guide`
  - Anthropic news: `https://www.anthropic.com/news`
- **On a new model**: (a) refresh this SOTA file (new particularities table),
  (b) bump the model floor in the `promptor` skill + Genesis launch prompt,
  (c) drop any newly-unsupported params, (d) re-test a representative launch
  prompt at the new default effort.
- **Layer 0 candidate**: `feedback_keep_prompts_on_latest_opus_floor.md` (recurring
  discipline) + optionally a `/schedule`d monthly check or a CronCreate routine.

## Sources (primary)

- What's new in Claude Opus 4.8 — https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-8
- Prompting best practices — https://platform.claude.com/docs/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices
- Introducing Claude Opus 4.8 — https://www.anthropic.com/news/claude-opus-4-8
- Effort parameter — https://platform.claude.com/docs/en/build-with-claude/effort
- Adaptive thinking — https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking
- Mid-conversation system messages — https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages

## Secondary / corroborating

- TechCrunch (Dynamic Workflows, 2026-05-28) — https://techcrunch.com/2026/05/28/anthropic-releases-opus-4-8-with-new-dynamic-workflow-tool/
- MacRumors (coding + honesty gains) — https://www.macrumors.com/2026/05/28/anthropic-claude-opus-4-8/
- MarkTechPost (1,000-subagent cap, fast mode) — https://www.marktechpost.com/2026/05/28/anthropic-ships-claude-opus-4-8-alongside-dynamic-workflows-and-cheaper-fast-mode-with-workflows-capped-at-1000-subagents/

## Consumers

- Genesis `promptor` skill (model floor bump 4.7 → 4.8).
- Genesis project-launch system prompt.
- Cross-repo: candidate Layer 0 recurring discipline + pointer in
  `migration-VPS-OVH/research/INDEX.md` (deferred — separate repo/commit).
