<!-- SPDX-License-Identifier: MIT -->
---
name: v2.2.0 — Forgejo-first Trinity pivot for the Genesis bootstrap protocol
description: |
  Design spec for making Project Genesis bootstrap projects Forgejo-canonical
  (Sainte Trinité: LOCAL → Forgejo [SoT] → fan-out to VPS deploy / OVH backup /
  GitHub mirror) instead of GitHub-canonical. Replaces `gh` with the `tea` CLI,
  retargets the SSH identity + remote to git.myconciergerie.fr:222, swaps the
  GitHub PAT/web-repo-create flow for a Forgejo write:repository token +
  `tea repos create`, and adds an opt-in GitHub push-mirror step at bootstrap.
type: spec
status: proposed
created_at: 2026-06-04
deciders: operator + Claude
implements: migration-VPS-OVH ADR-010 D1 (Forgejo canonical + optional GitHub mirror)
target_version: v2.2.0
---

# v2.2.0 — Forgejo-first Trinity pivot

## Why

`migration-VPS-OVH` ADR-010 D1 + the 2026-05-21 Trinity reroute make **Forgejo
the canonical source of truth** for every Cowork repo:

```
LOCAL → FORGEJO [SoT] → fan-out  (a) VPS deploy
                                 (b) OVH Hébergement Pro backup
                                 (c) GitHub mirror (tertiary, demoted)
```

But the Genesis bootstrap protocol — the tool that *creates* projects — is still
**GitHub-canonical** (Phase 3 sets `origin = git@github.com-<slug>:…`, Phase 5.5
creates the repo on GitHub via web paste-back, Phase 6 verifies via `gh`). So
every project Genesis creates today is born GitHub-canonical and needs the manual
6-clone-style reroute of 2026-05-21 afterwards. `new-pc-bootstrap.md` closed this
gap for **cloning existing** repos (clones from Forgejo are born canonical) but
NOT for **creating new** ones. This spec closes the creation gap.

## Scope decisions (operator, 2026-06-04)

1. **Direction**: Genesis Forgejo-first (evolve phase-3 / phase-5.5 / phase-6).
2. **Forgejo client**: per SOTA research
   (`research/sota/2026-06-04_forgejo_programmatic_client_tea_vs_api.md`) →
   **`tea` CLI primary + `tea api`/curl fallback** (v0.14.1, actively
   maintained; 1:1 structural swap for `gh`).
3. **GitHub mirror**: **opt-in at bootstrap**, on the **operator's personal
   GitHub PAT** (ADR-010 D1 operator path = FREE manual push-mirror, same as the
   14 wave1/2 repos).

## Target architecture

### SSH identity (Phase 3)

Per-project SSH identity discipline is preserved — only the **host is
retargeted** from GitHub to the single Forgejo host:

```
Host forgejo-<slug>
  HostName git.myconciergerie.fr
  Port 222
  User git
  IdentityFile ~/.ssh/id_ed25519_<slug>
  IdentitiesOnly yes
```

- One dedicated ed25519 key per project (unchanged discipline).
- Public key registered at `https://git.myconciergerie.fr/user/settings/keys`
  (or via `tea` once logged in).
- Remote: `git remote add origin ssh://git@git.myconciergerie.fr:222/<owner>/<repo>.git`
  — note the `ssh://…:222/` form (port in URL), matching `new-pc-bootstrap.md`.

### Forgejo owner (consent card)

The consent card captures a **Forgejo owner** (org or user), not a GitHub owner:

- `alex-myc` — perso / cross-project tooling.
- `myconciergerieavelizy-cloud` — myc-family tenants.
- (registry: Layer 0 `reference_accounts_orgs_and_projects.md`.)

### Token model (Phase 5.5)

Single Forgejo **account-level token** with scope `write:repository`, created at:

```
https://git.myconciergerie.fr/user/settings/applications
```

`write:repository` covers everything the bootstrap needs: repo create + push +
pull requests + push-mirror config. (Repo-specific fine-grained Forgejo tokens
CANNOT create repos — account-level `write:repository` is required. SOTA note.)

Stored as `FORGEJO_TOKEN=<token>` in `.env.local` (gitignored). `tea` also
persists a login profile; the raw token still goes to `.env.local` for the
probes + the mirror step.

### Repo creation — simplified (Phase 5.5.3)

`gh repo create` could not create user-owned repos with a fine-grained PAT, which
forced the web-UI paste-back walkthrough. Forgejo `tea repos create` **works**
with a `write:repository` token, so the paste-back walkthrough is **replaced** by:

```bash
tea repos create --login <login> --name <repo> --owner <owner> --private
```

Web-UI paste-back at `https://git.myconciergerie.fr/repo/create` remains the
documented fallback for environments without `tea`.

### Three probes (Phase 5.5.4) — retargeted

| # | Probe | Command (Forgejo) | Expected |
|---|---|---|---|
| 1 | SSH | `ssh -T -p 222 -o StrictHostKeyChecking=accept-new git@git.myconciergerie.fr` (via alias `ssh -T forgejo-<slug>`) | Forgejo greeting line containing the username (e.g. `Hi there, <user>!` — Forgejo's banner, NOT GitHub's "successfully authenticated") |
| 2 | Token user | `tea api /user --login <login>` → `.login` (or `curl -H "Authorization: token $FORGEJO_TOKEN" .../api/v1/user`) | `<owner-or-user>` |
| 3 | Repo | `tea api /repos/<owner>/<repo>` → `.full_name`, `.default_branch`, `.private` | `<owner>/<repo>  main  true` |

Probe-1 banner string is version-dependent — frontmatter `expires_at` flags a
re-verify; the probe matches on the username substring, not the exact GitHub
sentence.

### GitHub mirror — opt-in (NEW Phase 5.5.6)

After the Forgejo repo + 3 green probes, offer the opt-in mirror step (default
N). On opt-in, the operator path (ADR-010 D1, FREE manual):

1. Create the empty GitHub mirror repo (operator's account, via `gh repo create`
   under the operator GitHub identity, or web paste-back). GitHub fine-grained
   PAT for the operator's OWN account CAN create repos via `gh` when logged in
   interactively — but to stay tool-uniform, web paste-back is the documented
   default; `gh repo create` is the fallback when the operator's `gh` is logged
   in.
2. Configure the Forgejo push-mirror via API (the wave2 pattern):

   ```bash
   curl -X POST -H "Authorization: token $FORGEJO_TOKEN" \
     -H "Content-Type: application/json" \
     "https://git.myconciergerie.fr/api/v1/repos/<owner>/<repo>/push_mirrors" \
     -d '{"remote_address":"https://github.com/<gh_owner>/<repo>.git",
          "remote_username":"<gh_owner>",
          "remote_password":"<GH_PAT>",
          "sync_on_commit":true,
          "interval":"8h0m0s"}'
   ```

   `<GH_PAT>` = operator personal PAT with **Contents: RW + Workflows: RW**
   (the wave2 lesson: without Workflows:write the mirror push silently refuses on
   repos that contain `.forgejo/` or `.github/` workflow files). Stored
   transiently; never written to the downstream repo. Recorded only as
   `GH_MIRROR_PAT` in `.env.local` if the operator wants re-runs.
3. Verify first sync: `POST …/push_mirrors-sync` → 204, then `git ls-remote`
   the GitHub side returns the bootstrap SHA.

If the operator declines the opt-in, the bootstrap stops at Forgejo-canonical and
the repo is flagged `mirror: pending` in `memory/reference/forgejo_<slug>_account.md`
so a later VPS-side wave-style pass can add it.

### Commit / PR / tag (Phase 6)

- Step 6.0 `gh` active-account pre-flight → **`tea` login pre-flight**: verify a
  `tea login` profile exists for `git.myconciergerie.fr` and resolves the right
  user; if absent, halt with `tea login add …` remediation.
- Bootstrap commit stays direct-to-main (the one exception — unchanged).
- Step 6.5 tag: `git push origin v0.1.0` over the Forgejo remote; optionally
  `tea releases create v0.1.0` for a Forgejo release object.
- Step 6.6 verify: `git ls-remote origin main` + `tea api /repos/<owner>/<repo>`.

## File-by-file change list

| File | Change |
|---|---|
| `skills/phase-minus-one/SKILL.md` (+ detection runbook) | Add `tea` to the detected/installed stack (install hint per OS). |
| `skills/genesis-protocol/phase-3-git-init.md` | SSH alias `github.com-<slug>` → `forgejo-<slug>` (HostName git.myconciergerie.fr, Port 222); remote `ssh://git@…:222/`; key-add target Forgejo; `plugin.json` `repository` template → Forgejo URL; `.gitignore` adds `FORGEJO_TOKEN`. |
| `skills/phase-5-5-auth-preflight/SKILL.md` | Title/flow → Forgejo; `tea login` instead of `gh auth`; repo-create via `tea repos create`; scope list → single `write:repository`; add Step 5.5.6 mirror opt-in; reference-file names → `forgejo_<slug>_account.md`. |
| `skills/phase-5-5-auth-preflight/consent-card.md` | Forgejo owner field; Forgejo token scope; mirror opt-in question; Chrome profile note for git.myconciergerie.fr. |
| `skills/phase-5-5-auth-preflight/ssh-keygen.md` | Alias block → `forgejo-<slug>`; key-add at Forgejo settings/`tea`; probe greeting. |
| `skills/phase-5-5-auth-preflight/pat-walkthrough.md` | Rewrite for Forgejo token UI (`/user/settings/applications`), single `write:repository` scope; `.env.local` key `FORGEJO_TOKEN`. |
| `skills/phase-5-5-auth-preflight/empty-repo-create.md` | Replace web paste-back with `tea repos create`; keep web fallback; remote `set-url` → Forgejo. |
| `skills/phase-5-5-auth-preflight/three-probe-test.md` | Retarget 3 probes to Forgejo (tea/curl), new greeting, full-pass helper. |
| `skills/phase-5-5-auth-preflight/playwright-automation.md` | Forgejo form selectors (TTL-flagged) for token + key + repo create; mirror form. |
| `skills/phase-5-5-auth-preflight/verification.md` | Reference-memory schemas → Forgejo fields + mirror status. |
| `skills/genesis-protocol/phase-6-commit-push.md` | Step 6.0 → `tea` login pre-flight; verify via `tea`/`git ls-remote`; optional `tea releases create`. |
| `skills/genesis-protocol/SKILL.md` | 7-phase table + concentrated-privilege map + exit conditions → Forgejo; remove "GitHub-only in v1.0" line, replace with "Forgejo canonical + opt-in GitHub mirror". |
| `CHANGELOG.md` | v2.2.0 entry. |
| `.claude-plugin/plugin.json` | version → 2.2.0. |

### Out of scope (this PR)

- **Meta-reroute of project-genesis's OWN origin** to Forgejo (it is still
  GitHub-canonical: `origin = git@github.com-genesis:…`). A separate chore,
  noted as Trinity dette — the plugin that honors the Trinity from creation
  should itself live on Forgejo.
- **Live end-to-end dogfood** (actually bootstrapping a real project
  Forgejo-first). Requires a target folder + live Forgejo write token + GitHub
  PAT; this is the post-merge validation gate, per Genesis's own dogfood pattern
  (skills dogfood on the first real downstream run).
- **Cross-repo INDEX pointer** in `migration-VPS-OVH/research/INDEX.md`
  (different repo, different worktree/commit).

## Backward compatibility

The change flips the **default** from GitHub-canonical to Forgejo-canonical. The
GitHub paste-back path is retained as the documented fallback inside each phase
file (so an environment without `tea` or without Forgejo reach can still
bootstrap GitHub-canonical and reroute later). No silent behavior change: the
consent card surfaces "Forgejo canonical (+ opt-in GitHub mirror)" explicitly.

## Verification (this PR, markdown-only)

1. Grep the skill tree for residual `github.com-<slug>` / `gh api` / `gh repo
   create` / `gh auth` / `GH_TOKEN` that should be Forgejo/`tea`/`FORGEJO_TOKEN`
   — every remaining `gh`/GitHub reference must be intentional (mirror step or
   documented fallback).
2. Cross-file consistency: SSH alias scheme, token env var name, reference-file
   names identical across phase-3 / phase-5.5 / phase-6.
3. Exit conditions in each phase file reference Forgejo artifacts.
4. CHANGELOG + plugin.json version coherent.

## Self-rating (filled at review)

- Pain-driven: ?/10 · Prose: ?/10 · Best-at-date: ?/10 · Self-contained: ?/10 ·
  Anti-Frankenstein: ?/10 — **Average: ?/10**
