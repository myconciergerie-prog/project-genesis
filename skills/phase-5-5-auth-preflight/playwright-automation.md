<!-- SPDX-License-Identifier: MIT -->
---
name: Phase 5.5 Playwright automation branch (Forgejo)
description: Optional branch that uses the Playwright MCP (installed at Phase -1 if the user opted in) to drive the Forgejo SSH key add, access-token creation, and repo creation forms programmatically — plus the optional GitHub-mirror repo form — with a known-selector TTL and hard fall-back to paste-back on any mismatch. Primary path is tea CLI; this branch only matters when tea is absent and the user opted into browser automation.
type: template
stage: 5.5.optional
expires_at: 2026-09-04
---

# Phase 5.5 — Playwright automation branch (Forgejo)

Opt-in automation layer over Steps 5.5.1 (public key add), 5.5.2 (token creation), 5.5.3 (repo create), and the optional 5.5.6 (GitHub mirror repo). Drives the **Forgejo** forms (and, for the mirror, GitHub) via the Playwright MCP server installed at Phase -1, only if the user explicitly opted in at the consent card AND `tea` is unavailable (the CLI path is preferred and needs no browser). Paste-back is always the safe baseline.

**Hard rule**: if any selector mismatches at runtime, the skill **immediately** falls back to paste-back for that step. No retry loops, no "close enough" selectors. The paste-back path is the contract.

**Selector snapshot date**: 2026-06-04 — re-verify when Forgejo updates the form layout. See `expires_at` in the frontmatter. After that date, the skill refuses to run the Playwright branch until a human re-validates the selectors.

## Pre-conditions

Before invoking any Playwright action:

1. `memory/reference/automation-stack.md` lists the Playwright MCP as healthy.
2. The consent card recorded `Playwright automation opt-in: yes`.
3. `tea` is absent (otherwise use the CLI path — no browser needed).
4. A Chrome profile session is active in the profile chosen at the consent card.
5. The `expires_at` date in this file's frontmatter is in the future.

If any pre-condition fails, log the specific failure and fall back to the paste-back template for that step.

## Step 5.5.1 — Add public SSH key via Playwright (Forgejo)

Target URL:

```
https://git.myconciergerie.fr/user/settings/keys
```

Navigation sequence:

1. `browser_navigate` to the URL.
2. `browser_click` the "Add Key" toggle/button to reveal the form (Forgejo collapses it by default).
3. `browser_type` into the **Key Name / Title** input — value is the SSH title from `ssh-keygen.md` Step 4.
4. `browser_type` into the **Content / Key** textarea — value is the public key content.
5. `browser_click` the **Add Key** submit button.
6. Wait for the key list to re-render and confirm the new key's fingerprint is visible.

**Fall-back trigger**: any `wait_for` that times out after 10 seconds, or any submission that does not re-render the list within 10 seconds. Fall back to `ssh-keygen.md` Step 4 paste-back.

## Step 5.5.2 — Create access token via Playwright (Forgejo)

Target URL:

```
https://git.myconciergerie.fr/user/settings/applications
```

Navigation sequence (follows the field order in `pat-walkthrough.md` Step 2):

1. `browser_navigate` to the URL.
2. `browser_type` into the **Token Name** input — the name value.
3. In the **Select permissions** section, set the **repository** group to **Read and Write** (`write:repository`); leave all other groups at **No Access**.
4. Set the **Expiration** to `{{EXPIRATION_DAYS}}` days out.
5. `browser_click` the **Generate Token** button.
6. Wait for the one-time token banner at the top of the page and **capture the token text** via `browser_snapshot` immediately after the click (Forgejo shows the token once and loses it on navigation).

**Token capture is the single riskiest Playwright step.** Mitigation:

- Call `browser_snapshot` immediately after "Generate Token" so the rendered DOM is frozen in the tool result.
- If selector-based capture fails, print the snapshot to the user: *"Copy the token value from above and paste it here — Forgejo will not re-display it."*

The captured token goes into `.env.local` as `FORGEJO_TOKEN` via the same sink as paste-back (`pat-walkthrough.md` Step 4), followed by `tea login add` if tea is later available.

**Fall-back trigger**: any selector timeout during Steps 2-5 falls back to `pat-walkthrough.md` paste-back from that step forward. Step 6 has the snapshot safety net and does not fall back — once the token is on screen, the only path is to capture it or force the user to re-create.

## Step 5.5.3 — Create empty repo via Playwright (Forgejo)

Target URL:

```
https://git.myconciergerie.fr/repo/create
```

Navigation sequence (follows `empty-repo-create.md` Step 1bis):

1. `browser_navigate` to the URL.
2. `browser_click` the **Owner** dropdown and select `{{FORGEJO_OWNER}}`.
3. `browser_type` into the **Repository Name** input — the repo name.
4. `browser_click` the **Visibility → Private** checkbox (for the Genesis default).
5. **Do not check any "Initialize Repository" option.** Leave them all unchecked.
6. `browser_click` the **Create Repository** button.
7. Wait for redirect to `https://git.myconciergerie.fr/{{FORGEJO_OWNER}}/{{REPO}}`.

**Fall-back trigger**: redirect does not land on the expected URL within 10 seconds. Fall back to `empty-repo-create.md` (tea/curl/web).

## Step 5.5.6 — Create GitHub mirror repo via Playwright (optional)

Only if the mirror was opted in AND the GitHub repo is created via browser (not `gh`). Target URL:

```
https://github.com/new
```

1. `browser_navigate` to the URL (in the operator GitHub Chrome profile).
2. Select Owner = the operator GitHub account.
3. `browser_type` the repo name.
4. Select **Private**, leave all "Initialize" boxes unchecked.
5. `browser_click` **Create repository**, wait for redirect.

The Forgejo push-mirror itself is configured via the Forgejo API (curl) in `SKILL.md` Step 5.5.6 — not via the browser.

## Known-selector health check

Before any step, navigate to `https://git.myconciergerie.fr/user/settings/keys` and confirm the key form toggle exists. If not, Forgejo's UI changed and the entire Playwright branch is disabled for this session. Record the drift in `memory/reference/automation-stack.md` under `selector_drift_detected_at`.

## Screenshot-on-failure

Every fall-back event triggers `browser_take_screenshot` before handing off, saved to `.claude/docs/superpowers/research/archive/playwright_fallback_{{DATE}}_{{STEP}}.png` for forensic review (not auto-repair).

## Exit condition

- Either the opted-in steps executed via Playwright, or any single step fell back to paste-back / tea / curl and subsequent steps continued.
- `memory/reference/automation-stack.md` updated with the run outcome.
- Control passes back to `SKILL.md`, which invokes `three-probe-test.md` regardless of path.

## Anti-Frankenstein

- Do not attempt to auto-repair a broken selector at runtime. One-miss → fallback, no retry loops.
- Do not store any token in the Playwright snapshot beyond the single turn where it is captured. Scrub it as soon as it is in `.env.local`.
- Do not automate SSH key generation itself — key material stays local and non-browser.
- Do not re-use form selectors past the `expires_at` date. Re-validate first.
- Prefer the `tea` CLI path entirely over this branch whenever tea is present.
