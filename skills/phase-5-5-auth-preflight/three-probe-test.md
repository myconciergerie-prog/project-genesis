<!-- SPDX-License-Identifier: MIT -->
---
name: Phase 5.5.4 three-probe pre-flight test (Forgejo)
description: Canonical three-probe Phase 5.5 exit gate for the Forgejo-first Trinity — SSH handshake against the per-project alias on port 222, FORGEJO_TOKEN /user identity, FORGEJO_TOKEN /repos/owner/repo — standalone so Phase 6, R1.1 session-open health checks, and downstream skills can reuse it
type: template
stage: 5.5.4
expires_at: 2026-09-04
---

# Phase 5.5.4 — Three-probe pre-flight test (Forgejo)

Three probes, three exit codes, one gate. If any probe fails, the skill does **not** advance to Phase 6 (or the optional 5.5.6 mirror); it surfaces a targeted recovery for the failing probe and re-runs `three-probe-test.md` from the top after recovery.

Why a standalone file: Phase 6 reads these probes as its entry condition, R1.1 session-open checks may re-run them on any future session, and other skills may reuse the probe definitions. One source of truth.

## Template variables

- `{{PROJECT_SLUG}}` — from the consent card
- `{{FORGEJO_OWNER}}` — from the consent card (org or user)
- `{{FORGEJO_USER}}` — the login the token + SSH key authenticate as
- `{{REPO}}` — from the consent card
- `{{HOST_ALIAS}}` — `forgejo-{{PROJECT_SLUG}}`

`TOKEN` below = `$(grep '^FORGEJO_TOKEN=' .env.local | cut -d= -f2-)`.

## Probe 1 — SSH handshake

Command:

```bash
ssh -T -o StrictHostKeyChecking=accept-new git@{{HOST_ALIAS}}
```

Expected: stdout / stderr contains a Forgejo authentication greeting naming `{{FORGEJO_USER}}` (e.g. `Hi there, {{FORGEJO_USER}}!`). Exit code is typically non-zero — Forgejo closes the connection after auth (no shell access). A non-zero exit **with the correct greeting** is success. The exact wording is Forgejo-version-dependent; match on the `{{FORGEJO_USER}}` substring, not GitHub's old "successfully authenticated" sentence.

### Failure modes

| Symptom | Diagnosis | Recovery |
|---|---|---|
| `Permission denied (publickey)` | Public key not added to Forgejo, or wrong account, or missing `Port 222` in the alias | Re-check `~/.ssh/config` (HostName git.myconciergerie.fr + Port 222); re-add the key per `ssh-keygen.md` Step 4 |
| Greeting names a different user | Key bound to a different Forgejo account | Remove from the other account, re-add to `{{FORGEJO_USER}}` |
| `Host key verification failed` | stale `~/.ssh/known_hosts` | `ssh-keygen -R "[git.myconciergerie.fr]:222"` then re-run |
| `Connection refused` / timeout | wrong port (fell back to 22) | Add `Port 222` to the alias (`ssh-keygen.md` Step 3) |
| `id_ed25519_{{PROJECT_SLUG}} does not exist` | key file missing | Re-run `ssh-keygen.md` Step 2 |

After recovery, re-run **only Probe 1**.

## Probe 2 — Token user identity

Command (tea primary, curl fallback):

```bash
tea --login {{FORGEJO_USER}} api /user | grep -o '"login":"[^"]*"'
# fallback:
curl -sf -H "Authorization: token $TOKEN" https://git.myconciergerie.fr/api/v1/user | grep -o '"login":"[^"]*"'
```

Expected: `"login":"{{FORGEJO_USER}}"`.

### Failure modes

| Symptom | Diagnosis | Recovery |
|---|---|---|
| `401` / empty | Token mis-copied, truncated, or expired | Re-create the token per `pat-walkthrough.md` (Forgejo never re-displays it) |
| A different login | Token belongs to the wrong account | Re-create under `{{FORGEJO_USER}}` |
| `tea: command not found` | tea not installed | Use the curl fallback, or surface `/phase-minus-one` to install tea |
| `.env.local: No such file` | token not persisted | Re-run `pat-walkthrough.md` Step 4 |

After recovery, re-run **only Probe 2**.

## Probe 3 — Repo existence and permissions

Command:

```bash
tea --login {{FORGEJO_USER}} api /repos/{{FORGEJO_OWNER}}/{{REPO}} \
  | grep -oE '"(full_name|default_branch|private)":("[^"]*"|true|false)'
# fallback:
curl -sf -H "Authorization: token $TOKEN" \
  "https://git.myconciergerie.fr/api/v1/repos/{{FORGEJO_OWNER}}/{{REPO}}" \
  | grep -oE '"(full_name|default_branch|private)":("[^"]*"|true|false)'
```

Expected (order may vary):

```
"full_name":"{{FORGEJO_OWNER}}/{{REPO}}"
"default_branch":"main"
"private":true
```

### Failure modes

| Symptom | Diagnosis | Recovery |
|---|---|---|
| `404` | Repo does not exist OR token lacks repo read | Verify via Step 3 of `empty-repo-create.md`; if it exists, re-check token scope `write:repository` |
| `403` | Token scope gap (needs `write:repository`) | Re-create token per `pat-walkthrough.md` |
| `default_branch` not `main` | created with a non-main default | Non-blocking if accepted; else set via repo Settings → Branches |

After recovery, re-run **only Probe 3**.

## Full-pass helper (three-in-one)

```bash
set -e
TOKEN="$(grep '^FORGEJO_TOKEN=' .env.local | cut -d= -f2-)"
ssh -T -o StrictHostKeyChecking=accept-new git@{{HOST_ALIAS}} 2>&1 | grep -q "{{FORGEJO_USER}}" && echo "SSH=ok" || { echo "SSH=fail"; exit 1; }
curl -sf -H "Authorization: token $TOKEN" https://git.myconciergerie.fr/api/v1/user | grep -q "\"login\":\"{{FORGEJO_USER}}\"" && echo "TOKEN=ok" || { echo "TOKEN=fail"; exit 2; }
curl -sf -H "Authorization: token $TOKEN" "https://git.myconciergerie.fr/api/v1/repos/{{FORGEJO_OWNER}}/{{REPO}}" | grep -q "\"full_name\":\"{{FORGEJO_OWNER}}/{{REPO}}\"" && echo "REPO=ok" || { echo "REPO=fail"; exit 3; }
echo "ALL=ok"
```

Exit codes: `1` = SSH, `2` = token, `3` = repo, `0` = all green. R1.1 can grep `ALL=ok`.

## Exit condition

- All three probes return their expected output.
- Full-pass helper prints `ALL=ok` with exit code 0.
- Control passes to `verification.md` for Step 5.5.5 (then the optional mirror Step 5.5.6).

## Anti-Frankenstein

- Do not treat a partial green as "good enough". All three probes must be green, in order.
- Do not advance past the gate if any probe is red, even if the user asks.
- Do not hand-edit `~/.ssh/config` or `.env.local` outside the recovery templates — every recovery points to a specific earlier step so the state stays auditable.
- Do not probe GitHub here. GitHub is only touched at the optional mirror Step 5.5.6.
