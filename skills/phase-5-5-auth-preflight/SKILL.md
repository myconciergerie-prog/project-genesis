---
name: phase-5-5-auth-preflight
description: Auth Pre-flight for Genesis downstream projects — Forgejo-first (Trinity SoT). Walks the user through dedicated SSH keygen against git.myconciergerie.fr:222, a Forgejo write:repository token, repo creation via `tea repos create`, the three-probe pre-flight (SSH, token user, repo), and an optional GitHub push-mirror (Trinity leg c). Every copy-paste value lives in its own isolated fenced block. Reads Phase -1 stack state to decide tea/curl/paste-back branches.
---

# Phase 5.5 — Auth Pre-flight (Forgejo-first)

This skill is the gate between "the dev machine is installed" (Phase -1) and "Genesis is about to write the first commit / push" (Phase 6). It wires the **Forgejo** identity — the canonical source of truth per `migration-VPS-OVH` ADR-010 D1 — before any write happens: dedicated SSH key on the Forgejo host (port 222), host alias, Forgejo `write:repository` token, empty target repo, and three green probes. GitHub is an **opt-in tertiary push-mirror** at the end (Step 5.5.6), never the canonical remote.

Full design rationale: `.claude/docs/superpowers/specs/2026-06-04-v2_2_0-forgejo-first-trinity.md` and the v1 learnings `.claude/docs/superpowers/specs/v1_phase_5_5_auth_preflight_learnings.md`.

## When to invoke

- The user types `/phase-5-5-auth-preflight`.
- The user says any of:
  - "run phase 5.5"
  - "auth pre-flight"
  - "lance la pre-flight auth"
  - "set up forgejo for this project"
  - "wire the git account for genesis"
- The Genesis protocol orchestrator invokes this skill as Phase 5.5, immediately before Phase 6 writes the first commit.
- At session open, if the current project folder contains no `memory/reference/ssh_*_identity.md` and no `.git/config` remote, surface `/phase-5-5-auth-preflight` as a one-line suggestion.

**Never auto-run without consent.** Phase 5.5 touches SSH keys, creates tokens, and binds the project to a real Forgejo identity — always ask first via `consent-card.md`.

## Prerequisites

- Phase -1 has completed — `memory/reference/automation-stack.md` exists and reports `git`, `tea` (or notes its absence → curl fallback), and a browser as healthy. If Phase -1 did not run, surface `/phase-minus-one` instead and exit.
- The user has a Forgejo account on `git.myconciergerie.fr` that owns — or can create under — the target repository (org membership for org-owned repos).
- The user is signed into the correct Chrome profile for any web fallback (Forgejo + the operator GitHub account for the mirror), per Layer 0 Chrome profile mapping.

## The flow — six numbered steps + optional mirror

Phase 5.5 is a linear flow. `tea` is the primary client (SOTA June 2026; see `research/sota/2026-06-04_forgejo_programmatic_client_tea_vs_api.md`); curl + web paste-back are documented fallbacks.

| # | Step | Purpose | User intervention |
|---|---|---|---|
| 5.5.0 | Consent + scope card | Confirm project, Forgejo owner, mirror opt-in, Chrome profile | One prompt |
| 5.5.1 | SSH keygen + key add | Dedicated ed25519 key, `~/.ssh/config` alias (Port 222), upload pubkey via tea/paste-back | Key add (tea = none; paste-back = 1) |
| 5.5.2 | Forgejo token | Create `write:repository` token, store `FORGEJO_TOKEN`, `tea login add` | One paste-back (token one-time view) |
| 5.5.3 | Repo create | `tea repos create` (token CAN create) — web/curl fallback | None on tea path |
| 5.5.4 | Three-probe test | `ssh -T`, `api /user`, `api /repos/<owner>/<repo>`, gated exit | None if green |
| 5.5.5 | Verification card | Health card, write `forgejo_<project>_account.md` + `ssh_<project>_identity.md` | Read the card |
| 5.5.6 | GitHub mirror (opt-in) | Trinity leg c: create GH mirror repo + Forgejo push-mirror via operator GH PAT | One paste-back (GH PAT) if opted in |

**Forgejo client path (tea primary):**

```bash
# Step 5.5.2 — register the login (after token capture)
tea login add --name <forgejo_user> --url https://git.myconciergerie.fr \
  --token "$(grep '^FORGEJO_TOKEN=' .env.local | cut -d= -f2-)"

# Step 5.5.1 — upload the per-project public key
tea --login <forgejo_user> keys add --title "<slug> (<owner> dev)" \
  --key "$(cat ~/.ssh/id_ed25519_<slug>.pub)"

# Step 5.5.3 — create the empty repo (no auto-init)
tea repos create --login <forgejo_user> --name <repo> --owner <owner> \
  --private=true --init=false
```

If `tea` is absent, each step has a curl / web-UI fallback in its sub-file. The three-probe test at 5.5.4 is unchanged regardless of path.

## Step 5.5.6 — GitHub mirror (Trinity leg c, opt-in)

Runs only if the consent card opted in. This is the **operator path** of ADR-010 D1 (FREE manual mirror on the operator's own GitHub account — distinct from the paid end-user mirror flow of the Genesis platform).

1. **Create the empty GitHub mirror repo** under the operator's GitHub account (web paste-back at `https://github.com/new`, or `gh repo create <gh_owner>/<repo> --private` if the operator's `gh` is logged in). Leave it empty (no README/init) — the mirror pushes the full history.
2. **Collect the operator GitHub PAT** — fine-grained, **Contents: Read and write + Workflows: Read and write** (the wave2 lesson: without Workflows:write the mirror push silently refuses on repos containing `.forgejo/` or `.github/` workflow files). Paste-back into `.env.local` as `GH_MIRROR_PAT` (gitignored). Never the Forgejo token.
3. **Configure the Forgejo push-mirror** (the wave2 pattern):

   ```bash
   FTOKEN="$(grep '^FORGEJO_TOKEN=' .env.local | cut -d= -f2-)"
   GHPAT="$(grep '^GH_MIRROR_PAT=' .env.local | cut -d= -f2-)"
   curl -sf -X POST -H "Authorization: token $FTOKEN" -H "Content-Type: application/json" \
     "https://git.myconciergerie.fr/api/v1/repos/<owner>/<repo>/push_mirrors" \
     -d "{\"remote_address\":\"https://github.com/<gh_owner>/<repo>.git\",
          \"remote_username\":\"<gh_owner>\",
          \"remote_password\":\"$GHPAT\",
          \"sync_on_commit\":true,
          \"interval\":\"8h0m0s\"}"
   ```

4. **Verify first sync**:

   ```bash
   curl -sf -X POST -H "Authorization: token $FTOKEN" \
     "https://git.myconciergerie.fr/api/v1/repos/<owner>/<repo>/push_mirrors-sync"   # expect 204
   ```

   Record `mirror: configured` in `forgejo_<slug>_account.md`. If the user declines the opt-in, record `mirror: pending` so a later VPS-side wave-style pass can add it.

**Security floor**: the GH PAT is a paste-back value, masked in output, only written to `.env.local`, never committed, never echoed. Creating the GitHub repo (visibility) is operator-driven, never automated by this skill.

## Files in this skill

- `SKILL.md` — this file; entry point and flow overview.
- `consent-card.md` — Step 5.5.0 template: project slug, Forgejo owner, token scope, mirror opt-in, Chrome profile, expiration.
- `ssh-keygen.md` — Step 5.5.1: per-project ed25519 key, `~/.ssh/config` alias (HostName git.myconciergerie.fr, Port 222, `IdentitiesOnly yes`), pubkey add via tea or paste-back.
- `pat-walkthrough.md` — Step 5.5.2: Forgejo `write:repository` token creation, `FORGEJO_TOKEN`, `tea login`.
- `empty-repo-create.md` — Step 5.5.3: `tea repos create` primary, web/curl fallback, remote bind to Forgejo:222.
- `three-probe-test.md` — Step 5.5.4: the canonical three Forgejo probes, gating, recovery branches.
- `playwright-automation.md` — conditional: if Playwright MCP is present, drive the Forgejo (+ GitHub mirror) forms; else paste-back.
- `verification.md` — Step 5.5.5 health card + canonical schemas for the two reference memory files + mirror status block.

## How the skill uses these files

1. Read `memory/reference/automation-stack.md` (Phase -1) to know which automations are available (tea, Playwright MCP, Chrome profile).
2. Render `consent-card.md` — collect project slug, Forgejo owner, mirror opt-in, expiration, Chrome profile. Record in `memory/reference/consent-log.md`.
3. `ssh-keygen.md` for Step 5.5.1 — keygen is always local; pubkey add via tea (if logged in) or paste-back.
4. `pat-walkthrough.md` for Step 5.5.2 — paste-back for the token capture (one-time view), then `tea login add`.
5. `empty-repo-create.md` for Step 5.5.3 — `tea repos create` (works with `write:repository`), web/curl fallback.
6. `three-probe-test.md` as Step 5.5.4. Every probe must pass.
7. `verification.md`, write the two reference files.
8. Step 5.5.6 mirror (this SKILL) if opted in.
9. Hand control back to the Genesis protocol for Phase 6.

## Canonical token scope — the Forgejo truth

A Genesis-downstream bootstrap needs exactly one Forgejo scope:

| Scope | Level | Why |
|---|---|---|
| **repository** | **Read and Write** (`write:repository`) | repo create + push + pull requests + push-mirror config |

This must be an **account-level** token (not a repo-specific one): Forgejo repo-specific tokens carry only `read/write:repository` + `read/write:issue` and **cannot create a repository**. An account-level `write:repository` token can. All other scope groups stay **No Access**. Org-owned repos additionally require the token user to be an org member with create rights (no `organization` scope needed for plain create).

## Isolated copy-paste rule — the v1 law

Every single value the user must paste into an external system lives in **its own dedicated fenced code block**, with nothing else inside it. Notes and context appear outside the block. This rule is non-negotiable — `v1_phase_5_5_auth_preflight_learnings.md` Learning 1.

## Security floor — what Phase 5.5 never automates

- **Private SSH key material**: stays on the machine, never printed.
- **Token capture** (Forgejo token, GH mirror PAT): the raw value appears once; written only to `.env.local`, never to an unencrypted channel, never auto-committed.
- **Signing in to Forgejo / GitHub**: if the Chrome profile is not signed into the right account, the skill hands control to the user.
- **2FA / hardware key prompts**: always user-driven.
- **Repo deletion or visibility downgrade**: never performed by this skill.

## Playwright branch — opt-in automation

If `memory/reference/automation-stack.md` lists Playwright MCP as healthy, the skill offers a one-line opt-in during the consent card. Paste-back is always the safe default. See `playwright-automation.md` for the Forgejo (+ GitHub mirror) selectors (TTL-flagged — UI changes invalidate them).

## Anti-Frankenstein reminders

- **Do not create more than one SSH key per project.** One ed25519 key, one host alias, one project.
- **Do not widen the token scope** beyond `write:repository`. The explicit single scope is the teaching surface and the safety floor.
- **Do not skip the three-probe test for speed.** The three probes are the gate.
- **Do not make Forgejo the mirror and GitHub the canonical.** Forgejo is the SoT; GitHub is the opt-in leg c. Reversing this is the exact regression this pivot fixes.
- **Do not skip the Workflows:write scope on the GH mirror PAT** — without it the push-mirror silently refuses on workflow-containing repos (wave2 lesson).
- **If the user says `frankenstein`**, stop immediately and back out of the last proposal.

## Exit condition

Phase 5.5 is complete when:

- `memory/reference/ssh_<project>_identity.md` exists with the key's fingerprint, alias (Port 222), and SSH config entry.
- `memory/reference/forgejo_<project>_account.md` exists with Forgejo owner, repo, token scope, expiration, three-probe outcome, and mirror status (`configured` / `pending` / `skipped`).
- The three probes (SSH, token user, repo) all returned green on the last run.
- `.env.local` contains `FORGEJO_TOKEN` (and `GH_MIRROR_PAT` if the mirror was configured) and is gitignored.
- If opted in, the GitHub push-mirror is configured and its first sync returned 204.
- Control is handed back to the Genesis protocol for Phase 6.
<!-- SPDX-License-Identifier: MIT -->
