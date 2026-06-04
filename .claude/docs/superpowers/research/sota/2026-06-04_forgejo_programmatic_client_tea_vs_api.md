<!-- SPDX-License-Identifier: MIT -->
---
name: SOTA 2026-06-04 — Forgejo programmatic client (tea CLI vs REST API) for repo-create + PR lifecycle
description: |
  State-of-the-art June 2026 for driving a self-hosted Forgejo instance from a
  local agent/automation context — creating repositories and managing the pull
  request lifecycle — to replace the `gh` CLI in the Genesis bootstrap protocol.
  Verdict: tea CLI primary + `tea api`/curl fallback, mirroring the existing
  `gh`-primary / paste-back-fallback pattern.
type: sota
created: 2026-06-04
expires_at: 2026-06-11
---

# SOTA — Forgejo programmatic client, June 2026

## Question

The Genesis bootstrap protocol (Phases 3 / 5.5 / 6) currently drives **GitHub**
via the `gh` CLI for repo creation and PR lifecycle. The Forgejo-first Trinity
pivot (ADR-010 D1 in `migration-VPS-OVH`) requires Forgejo to become the
canonical SoT. `gh` has no Forgejo backend. What is the SOTA way, in June 2026,
to create a repository and manage the PR lifecycle on a self-hosted Forgejo from
a local CLI / agent context?

## Findings

### `tea` CLI — the official forge CLI, actively maintained

- **Latest release: v0.14.1, 2026-05-14** (techknowlogick). The project is alive.
- Official command-line interface for Gitea, **fully compatible with Forgejo**
  (Forgejo is a Gitea hard-fork; the API surface tea targets is shared).
- Single lightweight binary, multi-instance (`tea login add` per server).
- Covers the entire bootstrap need:
  - `tea login add --name <n> --url https://git.myconciergerie.fr --token $TOKEN`
  - `tea repos create` (repo creation)
  - `tea pulls create` / `tea pulls merge` (PR lifecycle)
  - `tea releases create` (tag/release)
  - `tea api /...` — passthrough to the REST API for anything not wrapped.
- **Known gaps** (covered by `tea api` fallback, none in the bootstrap path):
  CI secrets, deploy keys, milestones.

### REST API — complete coverage, zero-install

- `POST /api/v1/orgs/{org}/repos` or `/user/repos` — repo create.
- `POST /repos/{owner}/{repo}/pulls`, `/pulls/{n}/merge` — PR lifecycle.
- `POST /repos/{owner}/{repo}/push_mirrors` — the GitHub mirror (Trinity leg c).
- Matches the existing VPS house-style (`migration-VPS-OVH` wave2 push-mirror
  scripts already drive Forgejo over curl + `forgejo admin` CLI).

### Token scopes — the load-bearing constraint

- Forgejo **fine-grained / repository-specific tokens** support ONLY
  `read:repository`, `write:repository`, `read:issue`, `write:issue`, and
  **cannot perform admin operations** (transfer, add collaborator, visibility
  change) — and **cannot create a repository**.
- Therefore repo creation needs an **account-level token with `write:repository`**
  (not a repo-specific one). This is the exact analog of the GitHub lesson
  already baked into the skill ("fine-grained PATs cannot create user-owned
  repos") — but Forgejo's `write:repository` account token DOES create repos,
  so `tea repos create` works where `gh repo create` did not. **Net
  simplification: the web-UI paste-back repo-create step disappears.**
- A single `write:repository` account token covers: repo create + push + pull
  requests + push-mirror config. Far simpler than GitHub's 5-row scope list
  (Contents / Metadata / PR / Workflows / Administration).

## Verdict (best-practice at date)

**`tea` CLI primary + `tea api`/curl fallback** — a 1:1 structural swap for the
existing `gh`-primary / paste-back-fallback pattern:

| Genesis flow (was `gh`) | Forgejo-first (`tea`) |
|---|---|
| `gh auth login` | `tea login add --url … --token $FORGEJO_TOKEN` |
| `gh repo create` (impossible w/ fine-grained → web paste-back) | `tea repos create` (works with `write:repository`) |
| `gh pr create` / `gh pr merge` | `tea pulls create` / `tea pulls merge` |
| (none) | `tea releases create` for the tag |
| paste-back fallback | `tea api /…` / curl fallback |

Cost: one install line in `phase-minus-one`. Forgejo token: single
`write:repository` account scope, created at
`https://git.myconciergerie.fr/user/settings/applications`.

## Sources

- tea repo — https://gitea.com/gitea/tea
- tea releases (v0.14.1, 2026-05-14) — https://gitea.com/gitea/tea/releases
- tea CLI reference — https://gitea.com/gitea/tea/src/branch/main/docs/CLI.md
- Forgejo access-token scopes — https://forgejo.org/docs/latest/user/token-scope/
- Forgejo API usage — https://forgejo.org/docs/v11.0/user/api-usage/
- Create a PR from git in Forgejo (Miek Gieben, 2026-01) — https://miek.nl/2026/january/28/create-a-pull-request-from-git-in-forgejo/

## Consumers

- `project-genesis` v2.2.0 Forgejo-first Trinity pivot (this repo).
- Cross-repo: register a pointer row in `migration-VPS-OVH/research/INDEX.md`
  per the cross-repo roll-up policy (deferred — separate repo / separate commit).
