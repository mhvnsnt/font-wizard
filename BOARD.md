# BOARD.md — who is working on what, right now

**Read this before you touch anything in this repo.** It exists for the
same reason as the league game's work board: two workers editing blind
is how files drift and work gets clobbered. Font work is slower than
game work, but a family folder edited by two people at once still
collides — specimens, READMEs, and build scripts are shared files.

## The rules

1. **Look before you start.** Read the Active Claims table, then check
   recent commits on the area you want: the family folder, `pipeline/`,
   or the docs. If someone is mid-work in your area, pick a different
   area or coordinate in your claim line.
2. **Claim before you edit.** One row per work item: date, agent/session,
   the exact files or family, one plain sentence on the job.
3. **One claim, one branch, one PR.** Work lands branch → PR → merge
   (see `AGENT_WORKFLOW.md`). Never push to `main` directly.
4. **Close your claim when you stop**, finished or not, and say the state
   you left behind (PR number, checks green/red, what is still missing).
   A stale claim older than a day with no commits is free for the next
   agent to take over — note the takeover in the row.
5. **Deletions are named.** If your work deletes anything, the claim row
   and the PR both say what and why. Unexplained deletions block the
   merge (anti-clobber laws, `AGENTS.md`).

## Active claims

| Date | Agent | Files / area | Doing what | State left behind |
|---|---|---|---|---|
| 2026-12-04 | Muse (owner's session, league side chat) | Repo process files only: `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` | Setting up the workshop/studio workflow system for this repo, adapted from the league game, matched to the repo's verified state | Font files, pipeline code, and existing docs untouched by this change |

## Recently closed

| Date | Agent | What happened |
|---|---|---|
| 2026-12-04 | Muse (owner's session) | PR #21 merged: league font-pack index files landed on main under `fonts/league-packs/` (merge commit `cae29a69`). LosAngelesCustom held by the license gate; no binaries in that PR (text-only route). |
| 2026-11-27 | Grok lane | PR #20 merged: PULL-IN-FIRST LAW added to `AGENTS.md`. |
| 2026-11-22 | Muse lane | PR #19 merged: `HANDOFF.md` pickup doc added. |

## Open, unclaimed

- **PR #18** (opened 2026-11-20, branch `muse/pre-decoded-first-rule`):
  "Add PRE-MADE PARTS FIRST rule to AGENTS.md" — still open, unmerged.
  It overlaps the pull-in-first law that PR #20 already landed. Needs an
  owner/agent decision: merge it, or close it as superseded. It is queue
  item Q2 — nobody works it until it is claimed here.
- **15 branches on the remote**, several long-lived (font WIP branches
  like `fonts/block-burner`, `feature/magnolia-rune-charset`). Which are
  done and which are live is not recorded anywhere yet — queue item Q6.
