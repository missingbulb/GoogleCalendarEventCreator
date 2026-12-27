## 2026-07-16 · born · Restructure local capture into a Claudinite local pack (#680)
- **Source:** the merge-on-green procedure in `dev/procedures/github.md`, first written in #383.
- **Actor:** @missingbulb (owner).
- **Model:** Claude Fable 5, per the commit trailer.
- **Mechanism:** a pack skill reached by its description, since the procedure matters only while
  driving a merge.
- **Landed:** #680.

## 2026-07-25 · reworded · Claudinite growth: conversation extract (#732)
- **Source:** the 2026-07-24 capture (worked under #717) and the Actions API.
- **Reason:** push-event runs do exist on `claude/**` branches, and `get_status` read pending six
  minutes after both check runs passed; `get_check_runs` is the only true reading.
- **Actor:** @missingbulb (owner).
- **Model:** Claude, per the commit trailer.
- **Landed:** #732 (Refs #731).

## 2026-07-26 · trigger-changed · Claudinite growth: conversation extract (#746)
- **Source:** the same capture: an executor run whose PR (#718) was incidental never loaded the
  skill, and hit two traps it documented.
- **Reason:** the description read as scoped to a deliberate merge; it now claims any PR a session
  opens and any "is CI green yet?" moment. It also gained the arm-auto-merge bullet: #718 sat green
  and unmerged for 63 of the session's 74 minutes.
- **Actor:** @missingbulb (owner).
- **Model:** Claude, per the commit trailer.
- **Mechanism:** the skill's description, plus a RULES.md pointer for the always-injected path.
- **Landed:** #746 (Refs #738).

## 2026-07-26 · reworded · Claudinite growth: dedup local packs against the canon (#737)
- **Reason:** the `get_check_runs`-not-`get_status` bullet is carried by the canon
  git-github-advanced skill.
- **Actor:** @missingbulb (owner).
- **Model:** Claude Sonnet 5, per the commit trailer.
- **Landed:** #737 (Refs #734).

## 2026-07-28 · trigger-changed · Claudinite growth: conversation extract (#771)
- **Source:** three captured sessions called the unmounted `merge-to-main` skill on "LGTM" first.
- **Reason:** the description claimed "LGTM"/"merge to main" and said `merge-to-main` is not mounted
  here.
- **Actor:** @missingbulb (owner).
- **Model:** Claude, per the commit trailer.
- **Mechanism:** the skill's description, plus a RULES.md bullet.
- **Landed:** #771 (Refs #770).

## 2026-07-28 · trigger-changed · Revert the LGTM lesson; bar personal preferences from packs (#778)
- **Reason:** the trigger phrase is the owner's, injected per session and changed without this repo
  hearing, and why a canon skill is not mounted is engine plumbing; neither belongs in a project
  pack. The phrase also left the auto-merge evidence.
- **Actor:** @missingbulb (owner).
- **Mechanism:** the skill's description, back to its #746 scope.
- **Landed:** #778 (Refs #770).

## 2026-07-30 · reworded · Claudinite growth: conversation extract (#797)
- **Source:** four captured sessions: the checkout was denied twice in one (57s idle), and cost 44s
  and 8s in others.
- **Reason:** the canon recipe's post-merge `git checkout main` is dead weight here: the capture
  script works against the fetched remote tip.
- **Actor:** @missingbulb (owner).
- **Model:** Claude, per the commit trailer.
- **Rejected:** a check - no working-tree state at Stop can observe an in-session git call.
- **Landed:** #797 (Refs #795).

## 2026-07-31 · reworded · Claudinite growth: conversation extract (#811)
- **Source:** four refused `enable_pr_auto_merge` attempts on PR #793, which then sat green 46
  minutes; refused again on #811 while its check was in progress.
- **Reason:** both refusals are state readouts; a green, conflict-free PR that failed to arm is
  squash-merged, never escalated.
- **Actor:** @missingbulb (owner).
- **Model:** Claude, per the commit trailer.
- **Landed:** #811 (Refs #808).

## 2026-08-11 · reworded · Growth dedup: prune three canon-covered local-pack items (#830)
- **Reason:** batched deferred-tool loading is canon.
- **Actor:** @missingbulb (owner).
- **Model:** Claude, per the commit trailer.
- **Landed:** #830 (Refs #818).

## 2026-08-11 · reworded · the post-merge fetch gets denied too (#814)
- **Source:** sessions of 2026-07-30/31 where the bare `git fetch origin main` was denied, once
  twice in a row.
- **Reason:** the denial is non-deterministic and not scoped to the checkout: one retry, then
  proceed.
- **Actor:** @missingbulb (owner).
- **Model:** Claude, per the commit trailer.
- **Landed:** #814 (Refs #813).

## 2026-08-17 · reworded · Claudinite growth: extract lessons (#937)
- **Source:** the same step recurred in #892, #894, #903.
- **Reason:** pass `run_in_background` on every CI-poll sleep from the first call.
- **Actor:** @missingbulb (owner).
- **Model:** Claude, per the commit trailer.
- **Landed:** #937 (Refs #910).

## 2026-09-20 · reworded · Claudinite growth: rule revalidation (#1227)
- **Reason:** a successful check-suite rollup can now arrive as an event, but delivery is not
  guaranteed.
- **Actor:** @missingbulb (owner).
- **Landed:** #1227.

## 2026-09-27 · reworded · Claudinite growth: dedup local packs (Refs #1349)
- **Source:** git-github's merge-to-main SKILL.md dropped the post-merge `checkout main && pull`
  step this section was contrasting itself against (canon now syncs `main` only for continued work,
  via `checkout main && reset --hard origin/main`).
- **Reason:** the paragraph's framing ("the canon merge recipe's post-merge step 5 is …") named a
  step canon no longer has; corrected to describe canon's current recipe, keeping the same
  fetch-not-checkout guidance and evidence.
- **Actor:** growth-dedup task (agent).
- **Model:** Claude Sonnet 5.

## 2026-09-28 · trigger-changed · Claudinite growth: extract lessons (#1375)
- **Source:** issue-1230's session (2026-09-13 hindsight-window capture) forced
  `claudinite-scheduler.yml` to a terminal state per the basics pack's "watch scheduled machinery"
  rule, then broke its own already-written backoff twice — the next MCP poll fired 2–3s after
  launching a 5–30s backgrounded sleep, seven times in 54s — because this skill's only trigger
  was a PR-scoped description, never loaded for a non-PR forced run.
- **Reason:** the poll-cheaply loop already written here is generic to any watched run, not only a
  PR's check-suite; widened the description to say so and gave the skill a real trigger so it
  force-loads before an agent starts polling a run it just forced.
- **Actor:** growth-extract task (agent).
- **Model:** Claude Sonnet 5.
- **Mechanism:** the skill's description, plus `force-load-on-tool-calls:
  mcp__github__actions_run_trigger`.
- **Landed:** #1375.

## 2026-10-21 · reworded · Claudinite growth: rule revalidation (#1556)
- **Source:** a probe in the cloud session: Chromium 141 at /opt/pw-browsers/chromium, and `gh api
  rate_limit` answering authenticated.
- **Reason:** the sandbox does have Chrome, and the shell can hold an API token; the skill claimed
  neither.
- **Actor:** Claudinite task rule-revalidation.
- **Landed:** #1562 (Refs #1556).

## 2026-10-25 · reworded · Claudinite growth: dedup local packs (Refs #1573)
- **Reason:** the canon unattended-agents rule driving-ci-gated carries the 5→10→15→30 rolling
  backoff, never-tight-poll and don't-subscribe-for-green; git-github-advanced's "An auto-merge
  refusal is not a verdict" carries the unstable/clean refusal readings and never re-arming on a
  loop. The skill keeps the narrower residue.
- **Actor:** growth-dedup task (agent).

## 2026-11-08 · reworded · Claudinite growth: rule revalidation (Refs #1617)
- **Source:** a probe in the cloud session: foreground `sleep 5` ran; `sleep 30` was refused with
  `Blocked: sleep 30 followed by: ... use Monitor with an until-loop ... or run_in_background:
  true`.
- **Reason:** the harness's block message no longer reads "standalone sleep 30"; the quoted string
  now matches it. The behaviour itself is unchanged.
- **Actor:** Claudinite task rule-revalidation.
- **Landed:** Refs #1617.

## 2026-11-22 · reworded · Claudinite growth: rule revalidation (Refs #1659)
- **Source:** a probe in the cloud session: no `capture-log.mjs` exists in the tree; the capture
  step is `cn growth capture`, which pushes the log onto `conversation-logs`.
- **Reason:** the skill cited a script and its header that are gone; the checkout advice stands,
  resting on the fetch-only diff base.
- **Actor:** Claudinite task rule-revalidation.
- **Landed:** Refs #1659.

## 2026-12-06 · reworded · Claudinite growth: rule revalidation (Refs #1696)
- **Source:** a probe in the cloud session: a standalone `sleep 30` was refused with `Blocked:
  standalone sleep 30. To wait for a condition, use Monitor with an until-loop ... To wait for a
  command you started, use run_in_background: true.`; foreground `sleep 5` ran.
- **Reason:** the quoted block message had changed again; the behaviour is unchanged.
- **Actor:** Claudinite task rule-revalidation.
- **Landed:** Refs #1696.

## 2026-12-27 · reworded · Claudinite growth: rule revalidation (Refs #1751)
- **Source:** a probe in the cloud session of an unattended run: a standalone foreground `sleep 30`
  ran to completion twice, unblocked; the earlier sessions' recorded `Blocked: standalone sleep 30`
  is not reproducible there.
- **Reason:** the block is not universal across sessions, so the rule now says it happens in some;
  backgrounding every sleep stays the safe habit.
- **Actor:** Claudinite task rule-revalidation.
- **Landed:** Refs #1751.
