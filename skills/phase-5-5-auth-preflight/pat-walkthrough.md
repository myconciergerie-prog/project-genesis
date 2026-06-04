<!-- SPDX-License-Identifier: MIT -->
---
name: Phase 5.5.2 Forgejo token walkthrough
description: Top-to-bottom walkthrough of the Forgejo access-token creation form, with every copy-paste value isolated in its own fenced block, using the single canonical scope write:repository (account-level token — repo-specific tokens cannot create repos). Replaces the GitHub fine-grained PAT flow for the Forgejo-first Trinity pivot.
type: template
stage: 5.5.2
expires_at: 2026-09-04
---

# Phase 5.5.2 — Forgejo access-token walkthrough

This file walks the user through Forgejo's access-token creation form **in the order the fields appear on the page**. Every value the user pastes into a field lives in its own isolated fenced code block (Learning 1). Any out-of-order instruction creates doubt and delays the user.

**Why an account-level token, not a repo-specific one**: Forgejo repository-specific (fine-grained) tokens only carry `read/write:repository` + `read/write:issue` and **cannot create a repository** (repo create is an account operation). The bootstrap needs to *create* the repo at Step 5.5.3, so the token must be **account-level** with `write:repository`. That single scope covers repo-create + push + pull requests + push-mirror config — far simpler than the old GitHub 5-row scope list.

**Form snapshot date**: 2026-06-04 — re-verify when Forgejo updates the form layout. See the `expires_at` field in the frontmatter.

## Template variables

- `{{PROJECT_SLUG}}` — from the consent card
- `{{FORGEJO_OWNER}}` — from the consent card (org or user)
- `{{FORGEJO_USER}}` — the Forgejo account login that owns the token
- `{{REPO}}` — from the consent card
- `{{EXPIRATION_DAYS}}` — from the consent card (30 / 60 / 90)

## Step 1 — Open the form

**URL to open** *(paste exactly the content of the code block below, nothing else, in the Chrome profile chosen in the consent card):*

```
https://git.myconciergerie.fr/user/settings/applications
```

If Forgejo asks the user to re-authenticate for the settings page, they do that first. The skill does not interfere.

## Step 2 — Fill the form top-to-bottom

The token form ("Generate New Token" / "Manage Access Tokens" section) has these fields. Each one gets its own code block.

### Token name

Forgejo label: **Token Name**

**Value to paste** *(paste exactly the content of the code block below, nothing else):*

```
project-genesis-{{PROJECT_SLUG}}-{{EXPIRATION_DAYS}}d
```

Rationale (outside the block, not for pasting): a unique, searchable name makes later rotation easy. Includes project, slug, and expiration window so a future audit sees the full metadata at a glance.

### Expiration

Forgejo label: **Expiration**

Pick a date `{{EXPIRATION_DAYS}}` days from today (Forgejo offers presets and a custom date). The skill records the date to `memory/reference/forgejo_{{PROJECT_SLUG}}_account.md` for future rotation warnings. Forgejo also offers `No expiration` — the skill **never** recommends it (security-floor violation).

### Permissions / Scopes

Forgejo label: **Select permissions** — a grouped list of scopes (each group has a No Access / Read / Read and Write selector).

Set **exactly one** group, leave all others at **No Access**:

| # | Scope group | Level | Why |
|---|---|---|---|
| 1 | **repository** | **Read and Write** (`write:repository`) | repo create + push + pull requests + push-mirror config |

Leave **organization**, **user**, **admin**, **issue**, **package**, **notification**, **misc** at **No Access** for the baseline bootstrap. None are needed.

**Note on org-owned repos**: if `{{FORGEJO_OWNER}}` is an org, the token user must be a member with repo-create rights in that org — `write:repository` on the user's own token plus org membership is sufficient; no `organization` scope is required to create a repo under an org the user can already write to. If repo-create returns 403 at Step 5.5.3, the user lacks org create-rights — surface that as the recovery, do not widen the token blindly.

## Step 3 — Generate the token

Click **Generate Token**. Forgejo renders the token **once** at the top of the page. It is an opaque hex-like string. The user **must copy the full token now** — Forgejo never shows it again. If they navigate away before copying, they delete the token and create a new one.

## Step 4 — Inject the token into `.env.local`

The user pastes the token back into the Claude Code conversation. The skill writes it to `.env.local`:

```bash
# From the worktree root, not the repo root
printf 'FORGEJO_TOKEN=%s\n' '<PASTED_TOKEN>' >> .env.local
```

**Safeguards** (the skill enforces these):

1. `.env.local` is already gitignored (verify via `git check-ignore .env.local` — must exit 0). If not, stop and add it to `.gitignore` first.
2. The token value is never echoed to stdout after this. The skill masks it in subsequent output.
3. Never `git add .env.local`, never display its contents, never push it anywhere.

## Step 5 — Register the tea login (primary client path)

If `tea` is present (Phase -1 / consent card), register a login profile so later steps use it:

```bash
tea login add --name {{FORGEJO_USER}} --url https://git.myconciergerie.fr \
  --token "$(grep '^FORGEJO_TOKEN=' .env.local | cut -d= -f2-)"
```

If `tea` is absent, skip — the curl fallback in `three-probe-test.md` and `empty-repo-create.md` uses the raw token directly.

## Step 6 — Quick sanity test

```bash
# tea path
tea --login {{FORGEJO_USER}} api /user | grep -o '"login":"[^"]*"'
# curl fallback
curl -sf -H "Authorization: token $(grep '^FORGEJO_TOKEN=' .env.local | cut -d= -f2-)" \
  https://git.myconciergerie.fr/api/v1/user | grep -o '"login":"[^"]*"'
```

Expected: the JSON `"login":"{{FORGEJO_USER}}"`.

If the output is a different login, the token belongs to the wrong account — stop and re-create under the correct user. If the call returns `401`, the token was mis-copied (trailing whitespace, partial paste). Recovery: re-create the token from scratch — Forgejo's one-time-view prevents re-reading.

This sanity test is not the full three-probe gate (Step 5.5.4) — it's a cheap early confirmation that the token itself is valid before we sink time into Step 5.5.3.

## Exit condition

- Forgejo token is created with scope `write:repository` and a bounded expiration.
- Token is stored in `.env.local` (gitignored) as `FORGEJO_TOKEN`.
- A `tea login` profile exists (if `tea` is present).
- `/user` returns `{{FORGEJO_USER}}`.
- Control passes to `empty-repo-create.md` for Step 5.5.3.

## Anti-Frankenstein

- Do not widen the scope to "all permissions" — `write:repository` is the explicit teaching surface and the safety floor.
- Do not auto-paste the token anywhere except `.env.local`. Never log it, never `echo` it.
- Do not skip the sanity test to "save a round-trip" — it catches the majority of paste typos.
- Do not create the token without an expiration. Always bounded.
