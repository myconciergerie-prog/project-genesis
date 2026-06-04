<!-- SPDX-License-Identifier: MIT -->
---
name: Phase 5.5.0 consent card
description: One-prompt consent collector that captures project slug, Forgejo owner, Forgejo token scope confirmation, token expiration window, SSH alias, GitHub-mirror opt-in (Trinity leg c), Chrome profile choice, and Playwright opt-in before any Phase 5.5 side effect runs
type: template
stage: 5.5.0
---

# Phase 5.5.0 — Consent card

Rendered once, at the start of Phase 5.5, before any keygen / token / repo creation. Every field defaults to a safe null — the user must actively pick a value for the skill to proceed. Consent is logged to `memory/reference/consent-log.md` so a future session can audit who approved what and when.

**Forgejo-first (Trinity).** Genesis bootstraps projects **Forgejo-canonical** — the source of truth is `git.myconciergerie.fr`, per `migration-VPS-OVH` ADR-010 D1. GitHub is an **opt-in tertiary push-mirror** (Trinity leg c), configured at the end of Phase 5.5 only if the user opts in. The legacy GitHub-canonical path remains as a documented fallback inside each phase file but is no longer the default.

## Template variables

- `{{PROJECT_SLUG}}` — derived from current directory name, e.g. `project-genesis`
- `{{FORGEJO_OWNER_DEFAULT}}` — `alex-myc` (perso/tooling) or `myconciergerieavelizy-cloud` (myc-family); from Layer 0 `reference_accounts_orgs_and_projects.md`
- `{{CHROME_PROFILES}}` — the list of Chrome profiles discovered via Layer 0 mapping
- `{{PLAYWRIGHT_PRESENT}}` — boolean from `memory/reference/automation-stack.md`
- `{{TEA_PRESENT}}` — boolean from `memory/reference/automation-stack.md` (Phase -1 detects `tea`)

## Card body

```
===== Phase 5.5.0 — Consent (Forgejo-first) =====

Project about to be auth-wired:
  Slug:              {{PROJECT_SLUG}}
  Git working dir:   {{CWD}}

Forgejo target (canonical SoT — git.myconciergerie.fr)
  [ ] Owner (org or user):    ___________________
       (e.g. alex-myc | myconciergerieavelizy-cloud)
  [ ] Repository name:        ___________________
       (usually matches the project slug — default: {{PROJECT_SLUG}})
  [ ] Visibility:             private  /  public
       (default: private — R10 anti-Frankenstein suggests private until v1.0.0)

Dedicated SSH key (Phase 5.5.1)
  [ ] Key file name:          id_ed25519_{{PROJECT_SLUG}}
  [ ] Host alias:             forgejo-{{PROJECT_SLUG}}
       (HostName git.myconciergerie.fr, Port 222)
  [ ] Confirm this will NOT replace an existing key:  yes / no
       (additive auth rule — never overwrite)

Forgejo access token (Phase 5.5.2)
  [ ] I confirm the canonical scope:
        - write:repository   (covers repo-create + push + PR + mirror)
       (account-level token — repo-specific tokens CANNOT create repos)
  [ ] Expiration window:      30 / 60 / 90 days   (default: 90)

GitHub mirror — Trinity leg c (Phase 5.5.6, optional)
  [ ] Configure Forgejo -> GitHub push-mirror at bootstrap?  y / N
       (default N — can be added later VPS-side via the wave-style pass)
  [ ] If yes, GitHub mirror owner:   ___________________
       (operator personal account, e.g. myconciergerie-prog)
  [ ] If yes, you will paste a GitHub PAT (Contents RW + Workflows RW)
       at Step 5.5.6 — never the Forgejo token.

Forgejo client (Phase -1)
  [ ] tea CLI present:        {{TEA_PRESENT}}
       (primary path; curl/`tea api` fallback if absent)

Chrome profile for paste-back steps
  [ ] Profile chosen:         ___________________
       (known profiles on this machine: {{CHROME_PROFILES}})
       Use the profile signed into Forgejo / the operator GitHub account.

Playwright automation (optional)
  [ ] Playwright MCP present:  {{PLAYWRIGHT_PRESENT}}
  [ ] Opt in to automate form pass-through?  y / N
       (default N — paste-back is always safe; opt in only if you want form clicks scripted)

=================================
```

## Rendering rules

1. Present every line on its own row — the user must be able to check or type into a single line without ambiguity.
2. The Forgejo owner and repo name lines are copy-paste-safe — their values go straight into commands later, so they must not contain trailing whitespace or markdown decoration.
3. Default values are shown but never silently applied. The skill asks explicitly.
4. If the user rejects any row, the skill stops and asks what to change. No silent defaults.
5. If the user says "all yes" or "go" the skill treats the defaults as accepted for every null row — including **mirror opt-in defaulting to N** (Forgejo-canonical only).

## What to do with the answers

Write the full card answers to `memory/reference/consent-log.md` with an entry:

```markdown
## Phase 5.5.0 consent — YYYY-MM-DD — {{PROJECT_SLUG}}

- Forgejo owner: {{OWNER}}
- Repository: {{OWNER}}/{{REPO}}
- Visibility: {{private|public}}
- SSH key: id_ed25519_{{PROJECT_SLUG}} (host alias forgejo-{{PROJECT_SLUG}})
- Forgejo token scope: write:repository
- Token expiration window: {{N}} days
- GitHub mirror opt-in: {{yes|no}} (owner: {{GH_MIRROR_OWNER|n/a}})
- tea CLI present: {{yes|no}}
- Chrome profile: {{PROFILE_LABEL}}
- Playwright automation opt-in: {{yes|no}}
- Approved by: user, {{DATETIME_ISO}}
```

If the consent log does not exist, create it with a one-line header. If it exists, append.

## Exit condition

- Every checkbox has a value or an explicit "skip".
- The consent log entry is written.
- Control passes to `ssh-keygen.md` for Step 5.5.1.

## Anti-Frankenstein

- Do not add fields to this card that the skill does not actually consume. Every field must feed a concrete later step.
- Do not collapse the token scope into "all scopes" for speed — `write:repository` is the single teaching surface and the safety floor.
- Do not auto-accept defaults silently — the user must see and confirm. The GitHub-mirror opt-in defaults to **N**: Forgejo-canonical is the baseline, the mirror is additive.
