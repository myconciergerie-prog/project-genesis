---
name: promptor
description: 'Production-grade system-prompt template for the Anthropic ecosystem (Claude Opus 4.8 1M + MCP protocol). Two-phase operating mode (standby acquisition + creation), structured output (inference params + XML payload + edge cases + env vars), KV-cache optimized. Invoke when the user asks (verbatim binding-rule triggers) - "aide-moi à écrire / drafter / rédiger un prompt pour [Claude / opus / sonnet / haiku / claude api / anthropic]" - "architecture / architecte un prompt production-grade pour [use case]" - "optimise ce prompt pour KV cache / Context Caching / cache_control / prompt caching" - "reverse-engineere / reverse-engineer un prompt optimal pour [tâche stricte]" - or implicitly when about to write/modify any LLM prompt destined for an Anthropic-first project (extractor system prompts, agent personas, structured-output coercion). Audience: senior AI engineers, ML architects, researchers — peer-to-peer staff-engineer tone, density over clarity. Skip when audience is non-technical, prompt is trivial one-shot, or context is non-Anthropic.'
---

# Promptor — Anthropic prompt engineering template

This skill is a **1:1 mirror** of the Layer 0 pépite at
`~/.claude/memory/layer0/pepite_promptor_template_anthropic_prompt_engineering.md`.
This skill is the **canonical source of truth** ; the Layer 0 pépite is a synced
cache for sessions outside Genesis-bootstrapped projects (where this skill is not
installed). **Last sync: v1.6.0 @ 2026-04-19.** Drift between this skill and the
pépite is a merge-blocker — content edits land here first, then propagate to the
Layer 0 cache via the convention documented in the spec.

## When to invoke

**Explicit triggers** — any of these user phrases :

- "aide-moi à écrire / drafter / rédiger un prompt pour [Claude / opus / sonnet / haiku / claude api / anthropic]"
- "architecture / architecte un prompt production-grade pour [use case]"
- "optimise ce prompt pour KV cache / Context Caching / cache_control / prompt caching"
- "reverse-engineere / reverse-engineer un prompt optimal pour [tâche stricte]"

**Implicit triggers** — invoke even without explicit user request when :

- About to write or modify a runtime LLM prompt inside any Anthropic-first project
  (extractor system prompts, arbitration prompts, agent personas, structured-output
  coercion prompts)
- Reviewing or refactoring an existing Anthropic prompt where structure / KV-cache /
  failure modes / env-var discipline could be tightened

## When NOT to invoke

- **Non-technical / non-engineer user** — vulgarisation banned by template, incompatible
  with audience
- **Trivial one-shot prompt** — template assumes production context, surkill otherwise
- **Exploratory / brainstorm phase** before specs are clear — use `superpowers:brainstorming`
  skill first
- **Non-Anthropic context** (OpenAI / Gemini / local models) — calibrage MCP + KV-cache
  optimization is Anthropic-specific ; principles transfer conceptually but adapt the
  template

## Two-phase operating mode (high-level)

1. **Phase 1 standby** — acquire technical specs of the target. Render the standby
   card from `references/template.md` § "Phase 1 standby output", halt awaiting
   engineer specs. Generate NOTHING beyond the standby card.
2. **Phase 2 creation** — once specs in hand, render Parts A/B/C/D per the canonical
   XML in `references/template.md`. Observe global constraints (zero intro, zero
   outro, density over clarity, semantic XML + rigorous Markdown, peer-to-peer
   staff-engineer tone).

The full canonical XML lives in `references/template.md`. Read it in Phase 2 ;
this `SKILL.md` is the gate for Phase 1.

**Model floor: Claude Opus 4.8** (`claude-opus-4-8`, released 2026-05-28). Part A
gates sampling params by model (Opus 4.7+ uses `effort` + `thinking: adaptive`, not
`temperature`). Part B's `cache_control` directive uses the **1,024-token minimum on
Opus 4.8** (4,096 on Opus 4.7) and the mandatory `ServerName:tool_name` MCP reference
form, plus **mid-conversation system messages** (`role:"system"` after a user turn) to
update instructions in long agentic loops without breaking the prompt cache. Phase 1 Q2
acquires `effort` (default `high` on 4.8; `xhigh` recommended for coding/agentic) +
`thinking` + `max_tokens`. Grounds are in
`.claude/docs/superpowers/research/sota/2026-06-04_claude_opus_4_8_prompt_optimization.md`
(supersedes the 2026-04-19 anthropic-prompt-engineering report).

## Model-currency check — EVERY invocation (operator discipline 2026-06-04)

Before Phase 1, **always** confirm the prompt targets the latest Claude Opus, so
generated prompts use the model at full power:

1. Read `.claude/docs/superpowers/research/sota/2026-06-04_claude_opus_4_8_prompt_optimization.md`
   (or its successor) for the current `model_floor` + particularities.
2. If that file's `expires_at` has passed, do a quick check of the primary source
   `https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-<latest>`
   (+ `https://www.anthropic.com/news`) to confirm the current latest model ID. If a
   newer Opus shipped, refresh the SOTA file, bump the model floor here + in
   `references/template.md`, drop any newly-unsupported params, then proceed.
3. Use the confirmed latest model ID as the default target in the Phase 1 standby card.

This per-invocation check is the primary layer of the recurring model-update
discipline (companion layers: a `/schedule`d monthly remote routine + a VPS cron that
polls Anthropic release notes → ntfy). See Layer 0
`feedback_keep_prompts_on_latest_opus_floor.md`.

## Adaptation discipline

When adapting the template for a specific use case :

- **Adjust `<role>`** — replace "Promptor" + "Agent Expert" by domain-fit persona
  (e.g. "Data Engineer Expert SQL", "Security Researcher", "Legal Contract Drafter")
- **Keep the `<phase_*>` gates** — the discipline acquisition-before-creation is
  universal, do not dilute it
- **Adapt `<output_structure>`** — Parts A/B/C/D are modular ; replace by what makes
  sense for the domain (e.g. "Vectorisation strategy" instead of "MCP tools schemas"
  for a RAG pipeline)
- **Preserve `<global_constraints>` on tone + noise** — this is the heart of the
  audience-calibration

See `references/template.md` § "Adaptation points" for fuller guidance.

## Source of truth

This skill is canonical. The Layer 0 pépite at
`~/.claude/memory/layer0/pepite_promptor_template_anthropic_prompt_engineering.md`
is a synced cache, kept in lock-step via the manual sync convention documented in
the v1.6.0 spec. If you find drift between the two, the skill wins ; update the
pépite to match.
<!-- SPDX-License-Identifier: MIT -->
