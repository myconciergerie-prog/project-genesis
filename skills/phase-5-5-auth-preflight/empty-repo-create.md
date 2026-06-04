<!-- SPDX-License-Identifier: MIT -->
---
name: Phase 5.5.3 empty repo creation walkthrough
description: Create the empty target Forgejo repo via `tea repos create` (an account-level write:repository token CAN create repos, unlike GitHub fine-grained PATs) with a web-UI paste-back fallback, then bind the git remote to the Forgejo SSH alias on port 222
type: template
stage: 5.5.3
expires_at: 2026-09-04
---

# Phase 5.5.3 — Empty repo creation (Forgejo)

Unlike GitHub fine-grained PATs (which **cannot** create user-owned repos via API, forcing web paste-back), a Forgejo **account-level token with `write:repository` CAN create a repo**. So the primary path is the CLI — `tea repos create` — and the web-UI paste-back is the documented fallback for environments without `tea`.

(Forgejo *repo-specific* tokens still cannot create repos — that is why Step 5.5.2 captures an **account-level** `write:repository` token.)

**Form snapshot date**: 2026-06-04 — re-verify the web fallback when Forgejo updates the create-repo form. See `expires_at` in the frontmatter.

## Template variables

- `{{PROJECT_SLUG}}` — from the consent card
- `{{FORGEJO_OWNER}}` — from the consent card (org or user)
- `{{FORGEJO_USER}}` — the token/login user
- `{{REPO}}` — from the consent card (usually matches `{{PROJECT_SLUG}}`)
- `{{VISIBILITY}}` — `private` or `public` from the consent card
- `{{HOST_ALIAS}}` — `forgejo-{{PROJECT_SLUG}}`

## Step 1 (primary) — Create via `tea`

```bash
tea repos create --login {{FORGEJO_USER}} --name {{REPO}} --owner {{FORGEJO_OWNER}} \
  --private={{VISIBILITY == private}} --init=false
```

Notes:

- `--owner {{FORGEJO_OWNER}}` — creates under the org/user from the consent card. The token user must have create rights there (org membership). A `403` means the user lacks create-rights in that org — surface that, do not widen the token.
- `--private=true` for the Genesis default (`private`); `--private=false` for `public`.
- `--init=false` — **empty repo, no auto README/LICENSE/.gitignore.** Phase 4 already wrote `README.md`, `CHANGELOG.md`, `.gitignore`; an auto-init would conflict with the first push at Phase 6 (`! [rejected] main -> main`).

If `tea` is absent, use the **fallback** below; otherwise skip to Step 3.

## Step 1bis (fallback) — Create via web UI

**URL to open** *(paste exactly the content of the code block below, nothing else):*

```
https://git.myconciergerie.fr/repo/create
```

Open in the Chrome profile chosen in the consent card. Fill, each value in its own block:

**Owner** *(select in the dropdown):*

```
{{FORGEJO_OWNER}}
```

**Repository name** *(paste, nothing else):*

```
{{REPO}}
```

**Visibility:** check **Private** for the Genesis default (`{{VISIBILITY}}`).

**Initialize repository:** leave **every** init option UNCHECKED (no README, no .gitignore, no LICENSE). Empty means empty — Phase 4 already wrote those files locally.

Click **Create Repository**, then report `done`.

## Step 2 — (curl fallback for repo create, no tea + no browser)

```bash
TOKEN="$(grep '^FORGEJO_TOKEN=' .env.local | cut -d= -f2-)"
curl -sf -X POST -H "Authorization: token $TOKEN" -H "Content-Type: application/json" \
  "https://git.myconciergerie.fr/api/v1/orgs/{{FORGEJO_OWNER}}/repos" \
  -d '{"name":"{{REPO}}","private":true,"auto_init":false}'
# For a USER-owned repo (owner == token user), use /api/v1/user/repos instead.
```

## Step 3 — Verify the repo exists

```bash
# tea
tea --login {{FORGEJO_USER}} api /repos/{{FORGEJO_OWNER}}/{{REPO}} | grep -o '"full_name":"[^"]*"'
# curl fallback
curl -sf -H "Authorization: token $(grep '^FORGEJO_TOKEN=' .env.local | cut -d= -f2-)" \
  "https://git.myconciergerie.fr/api/v1/repos/{{FORGEJO_OWNER}}/{{REPO}}" | grep -o '"full_name":"[^"]*"'
```

Expected: `"full_name":"{{FORGEJO_OWNER}}/{{REPO}}"`.

If `404`, the repo was not created (or the owner string is wrong). If `403`, the token lacks `write:repository` or the user lacks org create-rights. Recovery per the matching message above.

## Step 4 — Configure git remote in the worktree

From the Genesis worktree root:

```bash
git remote set-url origin ssh://git@git.myconciergerie.fr:222/{{FORGEJO_OWNER}}/{{REPO}}.git
```

Note the `ssh://…:222/` form (the SSH port lives in the URL for Forgejo), and the host is the canonical Forgejo host. If you prefer the alias form, `git@{{HOST_ALIAS}}:{{FORGEJO_OWNER}}/{{REPO}}.git` also works because the alias already encodes HostName + Port 222 — but the explicit `ssh://…:222/` form matches `new-pc-bootstrap.md` and is unambiguous.

Verify:

```bash
git remote -v
```

Expected (both lines point at the Forgejo host on port 222 — NOT github.com):

```
origin  ssh://git@git.myconciergerie.fr:222/{{FORGEJO_OWNER}}/{{REPO}}.git (fetch)
origin  ssh://git@git.myconciergerie.fr:222/{{FORGEJO_OWNER}}/{{REPO}}.git (push)
```

If either line shows `github.com`, re-run the `git remote set-url` command. Wrong-host remotes are the most common source of "permission denied" at Phase 6's first push.

## Exit condition

- Target repo exists at `{{FORGEJO_OWNER}}/{{REPO}}` on `git.myconciergerie.fr`.
- The repo-existence probe returns `full_name = "{{FORGEJO_OWNER}}/{{REPO}}"`.
- Git remote origin is bound to the Forgejo host on port 222.
- Control passes to `three-probe-test.md` for Step 5.5.4.

## Anti-Frankenstein

- Do not `--init` / check "Initialize repository". The empty state is a contract with Phase 6.
- Do not create the repo before the token is verified (Step 5.5.2 sanity) — a broken token plus a created repo is a worse state than no repo.
- Do not fall back to creating the repo on GitHub. Forgejo is canonical; GitHub is only the opt-in mirror at Step 5.5.6.
- Do not paste form values inside a table cell or sentence — isolated code block only.
