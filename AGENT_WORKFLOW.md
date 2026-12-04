# AGENT_WORKFLOW.md — how an agent works in font-wizard

For any agent (Muse, Grok, Copilot, Aider, or a human in agent mode)
picking up work here. `AGENTS.md` holds the standing laws; this file is
the step-by-step that obeys them. The boss is the owner, mhvnsnt:
direct, work-first, no arguing in circles, failures reported plainly
and first.

## 1. Pick up

1. Read `WORKSHOP.md`, then `BOARD.md`, then `HANDOFF.md`. Then the top
   item of `WORK_QUEUE.md` you are taking, and the family's own README
   if the job touches a family.
2. Check the board for an active claim in your area and recent commits
   on the paths you will touch. Work you did not look at is work you
   are about to clobber.
3. **Claim it**: add your row to `BOARD.md` (date, agent, exact files,
   one sentence) — in the same PR as the work, or as a small board-only
   PR if the job is long.

## 2. Work

4. Branch off current `main`, short-lived and named for the job
   (the repo's history uses names like `league-packs`,
   `handoff-20261122`, `docs/no-data-loss-rules`). Never work on `main`.
5. **Pull in first**: before building any font, tool, or script from
   scratch, search for existing finished work — in this repo
   (`fonts/`, `pipeline/`, `tools/`), in free font libraries via
   `api/federate.py`, and in the owner's other repos. The PR body says
   what was searched (PULL-IN-FIRST LAW, `AGENTS.md`).
6. **License gate, before files move**: this repo is PUBLIC. Confirm
   every font/source you add permits distribution of the result.
   LosAngelesCustom is the standing example of a HOLD — do not add it,
   do not "just include the TTF", do not route around the gate.
7. Build with the pipelines in `PIPELINES.md` and the toolchain in
   `TOOLCHAIN.md`. Work on copies in `work/<family>/`; originals and
   other agents' files are not yours to rewrite.
8. **No secrets, ever**: no credentials in any file or commit. If a tool
   needs a key, it does not belong in this repo's flow — stop and say so.

## 3. Land

9. Before the PR: read your own deletion list (`git diff --stat` /
   D-filter). Every deletion must be one your task intended — otherwise
   STOP and report (anti-clobber). Run gitleaks. Run the manual
   verification minimum in `PIPELINES.md` §4 and paste real output in
   the PR body — no "verified" without proof.
10. Open the PR against `main`. Body states: what changed, what was
    searched (pull-in-first), license verdict for anything added,
    deletions (or "none"), and verification output.
11. Merge only when: GitHub says mergeable, the no-deletion guard is
    green, deletions are explained, and the merged result is the work
    the PR claimed. Merge commit, never squash/rebase/force. If it is
    red or conflicting, leave it open with a comment naming the blocker
    — that is a report, not a failure to hide.
12. Binaries do not ride this flow through the connector (text only).
    If your job produces font binaries, the PR carries the text
    (README, specimen notes, manifest entries) and the binaries are
    queued for the owner's own git push — say exactly that in the PR,
    the way PR #21 did.

## 4. Close out

13. Close your board claim with the state you left: PR number, merged
    or open-and-why, checks green/red, anything still missing.
14. Update `HANDOFF.md` in the same PR whenever done / in-progress /
    blocked state changed, and move the queue item in `WORK_QUEUE.md`.
15. Report to the owner in plain words: what landed, where, and what is
    next — lead with failures or holds, not with the good news.

## Standing don'ts (from hard lessons in this repo's laws)

- Don't push to `main` directly; don't force-push, rebase, or amend
  pushed work; don't delete branches or files without the owner's
  approval and a backup (no-data-loss rules).
- Don't commit from a partial/sparse tree — a tree missing files you
  didn't delete is damaged, not a deletion list.
- Don't claim a font is built/shipped until you have loaded the TTF
  and looked at the specimen yourself.
- Don't leave a job as "done" in a local folder. If it is not in the
  repo, it is not done.
