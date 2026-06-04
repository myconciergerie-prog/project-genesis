<!-- SPDX-License-Identifier: MIT -->
---
name: Phase 6 + Phase 7 — First commit, push, tag, resume prompt, session archive (Forgejo-first)
description: Runbook for Phase 6 (staging review → first commit → push to Forgejo → tag v0.1.0, optional tea release) and Phase 7 (write resume prompt + invoke session-post-processor to archive the bootstrap session). These two phases run back-to-back because Phase 7 depends on Phase 6's tag existing, and both together form the clean handoff from bootstrap to first real session.
---

# Phase 6 + Phase 7 — First commit, tag, resume prompt, session archive (Forgejo-first)

Phase 6 turns the staged bootstrap tree into a real commit, pushes it to the **Forgejo** canonical remote, and tags `v0.1.0`. Phase 7 writes the resume prompt for the next session and invokes `session-post-processor` to archive the bootstrap session's JSONL transcript to a redacted Markdown archive. Both phases run back-to-back because:

1. Phase 7's session archive references the tag created at Phase 6.
2. Phase 7's resume prompt summarizes the Phase 6 commit + push outcome.
3. The session-post-processor invocation at Phase 7 is the orchestrator's last tool call before the genesis report.

Phase 6 is the last concentrated-privilege phase (writes to the Forgejo remote). Phase 7 is the cleanup + handoff.

## Prerequisites

- Phase 5.5 is complete — SSH identity (Forgejo alias, port 222), `FORGEJO_TOKEN`, empty Forgejo repo, three probes all GREEN. If the GitHub mirror was opted in, it is configured (Step 5.5.6).
- The working tree in the target folder has all Phase 1–4 files staged (`git status` shows a full tree under "Changes to be committed").
- `.env.local` contains `FORGEJO_TOKEN` (and `GH_MIRROR_PAT` if mirroring) and is gitignored.
- `CLAUDE.md`, `memory/MEMORY.md`, rules, research cache, memory scaffolding, master vision, README, CHANGELOG are all present.
- The top-level consent card from `SKILL.md` Step 0 is still in effect.

## Phase 6 — The flow

### Step 6.0 — `tea` login pre-flight

Before any Phase 6 action that touches the Forgejo remote (Step 6.3 push, Step 6.5 tag, Step 6.6 verification — and the `tea pulls create` pattern that kicks in from v0.2.0 onwards), verify that a `tea` login profile exists for `git.myconciergerie.fr` and resolves the right user. Without this, an API verification or a later `tea pulls create` fails with an opaque error that hides the real cause (no login / wrong login).

**Resolve the target owner/user** (first-match wins):

1. `git -C <target_folder> remote get-url origin 2>/dev/null` — if a remote is set, parse the owner segment from `ssh://git@git.myconciergerie.fr:222/<owner>/<repo>.git`.
2. `memory/reference/forgejo_<slug>_account.md` — the Forgejo owner + user captured at Phase 5.5.
3. Fall back to the Forgejo owner field from the Step 0 top-level consent card.

**Compare and dispatch**:

```bash
tea login list 2>/dev/null    # look for a login whose URL is https://git.myconciergerie.fr
```

- **A matching login exists and its user resolves** → GREEN. Proceed to Step 6.1. (Confirm with `tea --login <user> api /user` returning the expected login.)
- **No login for git.myconciergerie.fr** → halt with:

  ```
  ❌ Step 6.0 — tea has no login for git.myconciergerie.fr

  Target owner : <target_owner>

  Remediation:
    tea login add --name <forgejo_user> --url https://git.myconciergerie.fr \
      --token "$(grep '^FORGEJO_TOKEN=' .env.local | cut -d= -f2-)"
    # then re-invoke the orchestrator.
  ```

- **A login exists but resolves to the wrong user** → halt with the same remediation, noting the mismatch and asking the user to add/select the correct `--login`.

**curl-only environments** (no `tea`): Step 6.0 instead verifies `FORGEJO_TOKEN` resolves the right user via `curl -sf -H "Authorization: token $TOKEN" https://git.myconciergerie.fr/api/v1/user`. Same halt-on-mismatch.

**Mode dispatch** (see `SKILL.md § Mode dispatch`): Step 6.0 is a **category A structural stop**. A missing/mismatched login halts the orchestrator in every mode — proceeding would produce an opaque API failure downstream, strictly worse than halting with a clear remediation. `tea` is additive (multiple logins coexist); no credential is removed.

### Step 6.1 — Pre-commit review

Run `git status` and list every staged file. Render a short summary card:

```
📦 Ready to commit (first bootstrap commit)

Target repo : <owner>/<repo>  @ git.myconciergerie.fr (canonical SoT)
Mirror      : <github mirror configured | pending | none>
Tag         : v0.1.0 (created after the commit)

Files staged (<count>):
  CLAUDE.md
  .gitignore
  README.md
  CHANGELOG.md
  memory/MEMORY.md
  memory/master.md
  memory/project/bootstrap_intent.md
  memory/project/sessions/INDEX.md
  memory/journal/INDEX.md
  memory/pepites/INDEX.md
  memory/reference/{ssh_<slug>_identity,forgejo_<slug>_account}.md
  memory/{user,feedback,themes}/README.md
  .claude/docs/superpowers/rules/v1_rules.md
  .claude/docs/superpowers/research/INDEX.md + <N> seed entries
  .claude-plugin/plugin.json           (if is-a-plugin: yes)
  skills/README.md                     (if is-a-plugin: yes)
  memory/project/<lock>_frozen_scope_lock.md  (if scope locks)

Proceed with first commit?  (yes / inspect / abort)
```

- **yes** → proceed to Step 6.2
- **inspect** → render a `git diff --cached --stat` output and ask again
- **abort** → exit cleanly, leave the staged state in place

**Mode dispatch**: the pre-commit review is a category C consent gate adjacent to the first-push concentrated privilege. `detailed` and `semi-auto` both block (the first push to a brand-new remote is unrecoverable without manual intervention). In `auto` the card is an informational log and Step 6.2 proceeds; the user can still interject `pause` / `abort` before Step 6.3.

### Step 6.2 — First commit

The commit message is multi-line and structured so `git log` shows an auditable trail of the bootstrap phases. Use a HEREDOC (bash/zsh/git-bash) or a file-backed `-F` fallback (any shell).

**Preferred form (bash / zsh / git-bash on Windows)**:

```bash
git -C <target_folder> commit -m "$(cat <<'EOF'
feat(bootstrap): initial Genesis bootstrap of <project name> [v0.1.0]

Seeded via Project Genesis 7-phase protocol:
- Phase -1 dependencies pre-flight
- Phase 0 seed loading from config.txt
- Phase 1+2 rules, memory architecture, research cache
- Phase 3+4 git init, per-project SSH identity, project-specific seeds
- Phase 5.5 auth pre-flight (Forgejo SSH + token + repo + 3-probe gate)
- Phase 6 this commit
- Phase 7 resume prompt + session archive (next)

License: <license>
Genesis version: <genesis_plugin_version>
EOF
)"
```

**Fallback form (any shell)**: write the message to `.git/COMMIT_BOOTSTRAP_MSG` (git ignores everything under `.git/`) and `git commit -F .git/COMMIT_BOOTSTRAP_MSG`.

No trailing `Co-Authored-By` line — the downstream project is user-owned.

### Step 6.3 — Push to the Forgejo remote

```bash
git -C <target_folder> push -u origin main
```

Expected: the empty Forgejo repo created at Phase 5.5 now has the first commit on `main`. If the push fails:

- **`error: src refspec main does not match any`** → the local branch is not yet `main`. Run `git branch -m master main` and retry.
- **`Permission denied (publickey)`** → SSH alias misconfigured (HostName/Port 222). Phase 5.5 should have caught this; surface the failure and halt.
- **`remote contains work you do not have`** → the repo was not empty (auto-init slipped through at Phase 5.5.3). Pull with `--rebase`, resolve, re-push.

If the GitHub mirror was configured (Step 5.5.6) with `sync_on_commit`, this push triggers the first mirror sync automatically — no extra action.

### Step 6.4 — Open the PR

The bootstrap commit is directly on `main`. The bootstrap is the one exception to R2 worktree/PR discipline: the first commit **is** `main`, because there is no base branch yet. The PR pattern (`tea pulls create` / `tea pulls merge`) kicks in at v0.2.0 onwards.

Therefore: **Phase 6 does NOT open a PR for the bootstrap commit.** Skip Step 6.4 for the bootstrap run. The remaining steps (6.5 tag, 6.6 verify) still apply.

### Step 6.5 — Tag `v0.1.0`

```bash
git -C <target_folder> tag -a v0.1.0 -m "v0.1.0 — initial Genesis bootstrap"
git -C <target_folder> push origin v0.1.0
```

Optionally create a Forgejo release object for the tag:

```bash
tea --login <forgejo_user> releases create --repo <owner>/<repo> --tag v0.1.0 \
  --title "v0.1.0 — initial Genesis bootstrap"
```

The tag is the proof-of-bootstrap. Phase 7's resume prompt references it.

### Step 6.6 — Verify the remote state

```bash
git -C <target_folder> ls-remote origin main
git -C <target_folder> ls-remote origin v0.1.0
```

Both should return non-empty results with matching SHAs. If either is empty, the push failed silently and the orchestrator halts.

Optional verification via API: `tea --login <forgejo_user> api /repos/<owner>/<repo>` (or curl `…/api/v1/repos/<owner>/<repo>`) — should return the repo metadata with `default_branch=main`.

If the GitHub mirror was configured, optionally confirm the mirror landed: `git ls-remote https://github.com/<gh_owner>/<repo>.git main` returns the same SHA (after the first sync interval / sync_on_commit).

## Phase 7 — The flow

### Step 7.1 — Write the resume prompt

Write `.claude/docs/superpowers/resume/<YYYY-MM-DD>_bootstrap_to_v0_2.md` in the target folder with:

```markdown
<!-- SPDX-License-Identifier: <license> -->
---
name: Resume prompt — <YYYY-MM-DD> bootstrap → v0.2.0 first real session
description: Handoff from the Genesis bootstrap session to the first real session of <project>. The bootstrap committed v0.1.0; v0.2.0 is the first application-specific work.
type: resume
previous_session: Genesis bootstrap
next_action: First real session — pick the first skill / feature to implement per <project>'s master vision.
---

# Resume prompt — <YYYY-MM-DD> bootstrap → v0.2.0

## Context — what the bootstrap session did

The bootstrap session ran the Genesis 7-phase protocol against this folder:

1. Phase -1 dependencies pre-flight verified the dev stack
2. Phase 0 parsed config.txt into memory/project/bootstrap_intent.md
3. Phases 1+2 landed rules, memory, and research cache
4. Phases 3+4 initialized git, SSH identity, and project-specific seeds
5. Phase 5.5 created the Forgejo identity (SSH + token + repo + 3-probe gate)
6. Phase 6 committed v0.1.0 and pushed to Forgejo main
7. Phase 7 (this prompt) closes out the bootstrap

**Current state**:
- Repo: <owner>/<repo> @ git.myconciergerie.fr (canonical SoT)
- GitHub mirror: <configured | pending | none>
- Main branch: at v0.1.0 on origin
- SSH alias: forgejo-<slug> (git.myconciergerie.fr:222)
- Token: FORGEJO_TOKEN in .env.local (gitignored)

## What v0.2.0 needs to do

v0.2.0 is the first real session. Pick the first deliverable per
memory/master.md's vision. For software projects: implement the first
feature end-to-end in a feat branch, tag v0.2.0. For plugin projects:
implement the first skill in skills/<skill_name>/ with its SKILL.md,
install-manifest.yaml, verification.md, tag v0.2.0. Follow R2 worktree
discipline — the bootstrap commit was the last time main received a
direct commit. PRs from v0.2.0 use `tea pulls create` / `tea pulls merge`.

## Things to NOT do in v0.2.0

- Do not skip R1.1 session open ritual
- Do not commit directly to main (use a feat worktree per R2)
- Do not reimplement Genesis's orchestrator logic — fix Genesis in the
  Genesis repo, not here
- Do not switch the canonical remote to GitHub — Forgejo is the SoT;
  GitHub (if present) is the opt-in mirror
- Do not wire hooks until at least three successful manual dogfood runs

## Exact phrase for the next session

Open Claude Code in the target folder and say:

    On démarre v0.2.0 — première session réelle après le bootstrap
    Genesis. Lis memory/master.md + memory/project/bootstrap_intent.md
    pour la vision, puis propose le premier livrable en feat worktree.
```

### Step 7.2 — Invoke `session-post-processor`

Invoke the sibling `session-post-processor` skill with the target folder as `cwd` and the current JSONL transcript as input. The seven-step flow runs (locate → parse → redact → emit → halt-on-leak → index → health card).

Because this is a **bootstrap session**, the JSONL contains:

- The **Forgejo token** as a paste-back value shown at Phase 5.5.2 — **MUST be redacted**
- The **GitHub mirror PAT** (if opted in) shown at Phase 5.5.6 — **MUST be redacted**
- The SSH public key — not secret, leave in place
- The SSH private key — never printed; the redaction pattern catches it if it appears
- Forgejo/GitHub usernames — identifiers, not secrets, not redacted

The halt-on-leak gate is the final safety net. Confirm the redaction-patterns set covers `FORGEJO_TOKEN` values and Forgejo token shapes in addition to GitHub PATs.

### Step 7.3 — Write the session memory entry

After the archive is written (halt-on-leak GREEN), write `memory/project/session_bootstrap_<YYYY-MM-DD>.md` with: session goal, phases 1-7 + outcomes, files created (count by category), git tag `v0.1.0`, time elapsed (if derivable), self-rating placeholder.

### Step 7.4 — Update `memory/MEMORY.md`

Append under the Project section:

```markdown
- [Session bootstrap — <YYYY-MM-DD>](project/session_bootstrap_<YYYY-MM-DD>.md) — Genesis protocol 7-phase run, v0.1.0 tagged, Forgejo-canonical
```

And the resume prompt reference:

```markdown
## Resume prompts

- [<YYYY-MM-DD> bootstrap → v0.2.0](.claude/docs/superpowers/resume/<YYYY-MM-DD>_bootstrap_to_v0_2.md)
```

### Step 7.5 — Second commit with the session memory additions

```bash
git -C <target_folder> commit -m "chore(bootstrap): session memory + resume prompt"
git -C <target_folder> push origin main
```

No new tag — `v0.1.0` is on the Phase 6 commit.

### Step 7.6 — Emit the genesis report

```
✅ Genesis bootstrap complete (Forgejo-canonical)

Project     : <name>
Folder      : <absolute path>
Repo        : <owner>/<repo> @ git.myconciergerie.fr
Mirror      : <github configured | pending | none>
Branch      : main @ <sha> (HEAD after chore commit)
Tag         : v0.1.0
License     : <license>

Phases executed:
  -1  Dependencies pre-flight .................. <skipped | green>
   0  Seed loading ............................. green
   1  Rules + memory ........................... green
   2  Research cache ........................... green
   3  Git init + SSH ........................... green
   4  Project seeds ............................ green
   5.5 Auth pre-flight ......................... green (3/3 probes)
   6  First commit + push + tag ................ green
   7  Resume prompt + session archive .......... green (halt-on-leak GREEN)

Files created   : <count>
Skills invoked  : phase-minus-one, phase-5-5-auth-preflight,
                  journal-system, session-post-processor,
                  pepite-flagging
Session archive : memory/project/sessions/<date>_bootstrap.md
Resume prompt   : .claude/docs/superpowers/resume/<date>_bootstrap_to_v0_2.md

Next action: open Claude Code in the target folder and start v0.2.0.
```

## Exit condition

Phase 6 + Phase 7 are complete when:

- `git log --oneline` shows at least two commits (Phase 6 bootstrap, Phase 7 chore)
- `git tag -l v0.1.0` returns `v0.1.0`
- Remote `origin` (Forgejo) has `main` and `v0.1.0` pushed
- `memory/project/session_bootstrap_<date>.md` + `memory/project/sessions/<date>_bootstrap.md` + the resume prompt all exist and are committed
- `memory/MEMORY.md` has pointers to the new session memory and resume prompt
- `session-post-processor` halt-on-leak returned GREEN (Forgejo token + any GH mirror PAT redacted)
- The genesis report has been emitted

## Common failures

- **Push to empty remote fails with `remote contains work you do not have`** — the Forgejo repo was not truly empty at Phase 5.5 (`--init` slipped). Pull with rebase, resolve, re-push. Record the incident.
- **Halt-on-leak RED at Phase 7.2** — the JSONL has a redaction miss (e.g. a Forgejo token shape not covered). The archive is deleted. Strengthen `skills/session-post-processor/redaction-patterns.md` before the downstream project's first real session.
- **Tag push fails with `tag already exists`** — a prior aborted bootstrap left a v0.1.0 tag. Stop, surface, ask whether to force-move or pick v0.1.1.
- **Second commit at Phase 7.5 fails with `nothing to commit`** — Phase 7 added no new files. Surface as a warning; investigate the missing resume prompt.
- **`tea api /repos/...` verification fails** — the token user is wrong or lacks `write:repository`. Stop, surface, direct to Phase 5.5 for rerun.

## Anti-Frankenstein reminders

- **Do not open a PR for the bootstrap commit.** The bootstrap is the one direct-to-main exception. All subsequent commits go via feat branch + `tea pulls`.
- **Do not squash the two commits into one.** Phase 6 and Phase 7 have distinct purposes; keeping them separate preserves auditability.
- **Do not auto-retry on halt-on-leak RED.** The gate is the gate.
- **Do not skip the session archive invocation "to save time".** It is the provenance record.
- **Do not customize the genesis report template.** Keep it uniform so `grep` across `memory/project/sessions/` works.
- **Do not push the bootstrap to GitHub as origin.** Forgejo is canonical; the GitHub mirror (if any) is driven by Forgejo's push-mirror, not by a second git remote.
- **If the user says `frankenstein`**, halt immediately.
