<!-- SPDX-License-Identifier: MIT -->
---
name: Phase 5.5 — Auth pre-flight (pointer to phase-5-5-auth-preflight skill)
description: Thin pointer file — Phase 5.5 of the Genesis protocol is handled entirely by the sibling skill `phase-5-5-auth-preflight` (Forgejo-first). This runbook documents the contract between the orchestrator and the sibling skill — slug passing, Forgejo owner, Chrome profile, mirror opt-in, Layer 0 references, and exit conditions — without duplicating the sibling's flow.
---

# Phase 5.5 — Auth pre-flight (thin pointer)

Phase 5.5 is **not implemented in this file**. It is implemented by the sibling skill at `skills/phase-5-5-auth-preflight/SKILL.md`, which owns the six numbered steps (5.5.0 consent card through 5.5.5 verification card) plus the optional GitHub-mirror Step 5.5.6, and the canonical Forgejo token scope (`write:repository`).

This pointer file exists for one reason: **the 1:1 mirror discipline with `memory/master.md`'s 7-phase table requires every phase to have an explicit home**.

If you are reading this looking for the auth flow itself, go directly to `skills/phase-5-5-auth-preflight/SKILL.md`. Everything below is orchestrator-side wiring, not auth mechanics.

## What the orchestrator passes to the sibling skill

At Phase 5.5 entry, the orchestrator has:

| Field | Source | Reason |
|---|---|---|
| Project slug | `memory/project/bootstrap_intent.md` (Phase 0) | Identifies the SSH key name, host alias, and reference memory filenames |
| Forgejo owner | Top-level consent card (`SKILL.md` Step 0) | Determines the token user + target repo owner (org or user, e.g. `alex-myc`) |
| Target repo name | `bootstrap_intent.md` (defaults to slug) | The empty repo to create at Step 5.5.3 |
| GitHub mirror opt-in (+ mirror owner) | Top-level consent card | Whether Step 5.5.6 configures the Forgejo→GitHub push-mirror (Trinity leg c) |
| Chrome profile | Top-level consent card, cross-referenced with Layer 0 `reference_chrome_profiles_machine.md` | Which Chrome profile is signed into Forgejo (and the operator GitHub account for the mirror) |
| Playwright MCP opt-in | Top-level consent card | If opted in (and tea absent), the sibling uses Playwright for form fills; otherwise tea/paste-back |
| License | `bootstrap_intent.md` | Shown on the repo create form (web fallback) |
| Token expiration window | `bootstrap_intent.md` OR Layer 0 default (90 days) | Recorded in `memory/reference/forgejo_<slug>_account.md` at sibling exit |

The orchestrator does **not** hand the sibling skill a token, an SSH private key, or any secret material. Every secret is generated **by** the sibling skill inside its own flow.

## What the orchestrator receives from the sibling skill

At Phase 5.5 exit, the orchestrator reads:

| Field | Location | How it is consumed |
|---|---|---|
| `memory/reference/ssh_<slug>_identity.md` | File written by sibling Step 5.5.5 | Proves the SSH identity is wired; Phase 6 uses the Forgejo host alias (port 222) from here |
| `memory/reference/forgejo_<slug>_account.md` | File written by sibling Step 5.5.5 | Proves the Forgejo account, token scope, expiration, three-probe result, mirror status |
| `.env.local` with `FORGEJO_TOKEN=<token>` (and `GH_MIRROR_PAT` if mirroring) | File written by sibling | Consumed by Phase 6 for `tea` API + (later) `tea pulls create` / `tea pulls merge` |
| Three-probe gate result | Health card at sibling Step 5.5.5 | Must be GREEN before Phase 6 can touch the remote |

If any of these is missing or the three-probe gate is RED, **the orchestrator stops**. There is no "partial auth" fallback — Genesis treats auth as binary.

## Why Phase 5.5 runs after Phase 4 and not before

1. The project slug comes from `bootstrap_intent.md` (Phase 0) but is also shown in the consent card as `<owner>/<repo>`, and the user may revise the repo name at Phase 4 review. The sibling reads the finalized value.
2. `.gitignore` must exist before `.env.local` is written — otherwise a stray `git add -A` would stage the token. Phase 3.7 writes `.gitignore`; the `.env.local` write happens after.
3. The sibling writes to `memory/reference/` — the directory must exist from Phase 1.2.
4. The sibling reads `memory/reference/automation-stack.md` to know whether `tea` / Playwright MCP are available — written during Phase -1.

## Why Phase 5.5 runs before Phase 6 and not as part of it

Phase 5.5 is a gate, not a preamble. Bundling "auth + commit + push" into one phase would combine two concentrated privileges — the anti-Frankenstein trap. Phase 5.5 concentrates the auth privilege; Phase 6 concentrates the write-to-remote privilege.

If Phase 6 fails after Phase 5.5 succeeded, the user has a complete auth setup to reuse in manual recovery (SSH key, token, empty repo all exist — they just never received the first push).

## Layer 0 references the sibling skill consults

| Layer 0 file | Consulted by | Why |
|---|---|---|
| `~/.claude/CLAUDE.md` → workflow patterns | Sibling Step 5.5.0 | Per-project SSH identity + FORGEJO_TOKEN/GH_TOKEN env override |
| `~/.claude/memory/layer0/workflow_github_and_tooling.md` | Sibling Step 5.5.6 | GitHub mirror PAT scope (Contents+Workflows RW — wave2 lesson) |
| `~/.claude/memory/layer0/reference_chrome_profiles_machine.md` | Sibling Step 5.5.0 | Chrome profile → account mapping |
| `~/.claude/memory/layer0/reference_accounts_orgs_and_projects.md` | Sibling Step 5.5.0 | Forgejo owner registry (alex-myc / myconciergerieavelizy-cloud) |
| `~/.claude/memory/layer0/rules_hard_discipline.md` | Sibling throughout | Additive auth, no new windows, isolated copy-paste rule |
| `migration-VPS-OVH` ADR-010 D1 + `docs/runbooks/new-pc-bootstrap.md` | Sibling throughout | Trinity doctrine: Forgejo canonical, GitHub opt-in mirror |

## How the orchestrator invokes the sibling

Conceptually:

```
phase_5_5_result = invoke_skill(
  "phase-5-5-auth-preflight",
  project_slug   = intent.slug,
  forgejo_owner  = consent_card.forgejo_owner,
  target_repo    = consent_card.target_repo,
  mirror_opt_in  = consent_card.github_mirror_opt_in,
  mirror_owner   = consent_card.github_mirror_owner,
  chrome_profile = consent_card.chrome_profile,
  playwright_opt_in = consent_card.playwright_opt_in,
  license = intent.license,
  token_expiration = consent_card.token_expiration or "90d",
)

if phase_5_5_result.three_probe_gate != GREEN:
  halt_with_error(phase_5_5_result.failure_reason)
  exit
```

In practice, v0.8.0+ is pure Markdown — the "invocation" is Claude reading the sibling SKILL.md, running the steps, and writing the output files.

## Exit condition

Phase 5.5 is complete when:

- `memory/reference/ssh_<slug>_identity.md` exists with the ed25519 fingerprint, Forgejo host alias (port 222), SSH config entry
- `memory/reference/forgejo_<slug>_account.md` exists with owner, repo, token scope, expiration, three-probe result, mirror status
- `.env.local` exists at target folder root with `FORGEJO_TOKEN=<token>` (and `GH_MIRROR_PAT` if mirroring), gitignored from Phase 3.7
- Empty target repo `<owner>/<repo>` exists on Forgejo
- If opted in, the Forgejo→GitHub push-mirror is configured and its first sync returned 204
- All three probes (SSH, token user, repo existence) returned GREEN on the last run
- Verification card at sibling Step 5.5.5 showed GREEN
- Control has returned to the orchestrator

## Anti-Frankenstein reminders

- **Do not duplicate the sibling skill's flow here.** This file is a contract + pointer.
- **Do not add fallback auth mechanisms** — if the sibling's gate is red, the orchestrator halts and the user owns the recovery.
- **Do not cache the token anywhere outside `.env.local`** in the target folder.
- **Do not bypass the three-probe gate for speed.**
- **Do not switch the canonical to GitHub** — Forgejo is the SoT; GitHub is the opt-in mirror.
- **If the user says `frankenstein`**, halt the orchestrator at Phase 5.5.
