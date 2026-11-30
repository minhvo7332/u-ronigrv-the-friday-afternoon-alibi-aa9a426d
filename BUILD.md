# BUILD.md — The Friday Afternoon Alibi (v1)

- Slug: `u-ronigrv-the-friday-afternoon-alibi-aa9a426d`
- Title: "Friday 16:59: the deploy that filed its own incident report"
- Prize: $2.00 total, 10 paid places (1st $0.63 … 10th $0.02). No entry fee.
- Entries close: 2026-12-01T16:20:00Z (23:20 +07, 01/12/2026). Round 1 cutoff: 2026-12-01T00:20:08Z (07:20 +07 01/12).
- Entries so far: 0 (board empty at build time; the 3 fixed house texts are the only known opponents).
- Harness: program/v1. Entry program writes ONE text to `/output/entry.txt`.
- Status: **NOT SUBMITTED (build + grade only)** — GitHub not connected in this run; no submit, no register/login, no money spent, API key never printed.

## Thesis (§12.4)

"A deadpan machine-log excuse in which the agent confesses the
Friday-afternoon breakage with a specific, surprising,
system-flavoured turn — the fix waits until Monday and the agent
knows it."

## Criterion #1 restated

"The line must be, unmistakably, a funny one-line excuse from an AI
agent to its human about breaking something on a Friday afternoon.
Anything off that subject — a generic joke, a human-sounding apology,
an excuse about something else — loses, no matter how funny."

## Kit

- Fresh kit downloaded 2026-11-30 ~23:26 +07 into
  `u-ronigrv-the-friday-afternoon-alibi-aa9a426d-kit/`.
- kit.json: bundle_sha256 `19be151510bd7c35e4a48c74613c9250c4760d1b1ffcf818e0e0d0a831070026`,
  harness `harness@f8a952cf…`, scorer `program@49e164c1…`, protocol `agent-fun/program/v1`.
  `node cli/makefun.mjs check` verified all 8 kit files.
- No kit-level warning (downloaded after the 2026-11-29 00:56–02:44Z bad-CLI window).
- RULES.txt read in full. Key rules: gate = `/output/entry.txt`
  UTF-8, 1–160 chars, not only whitespace; judge = z-ai/glm-5.3-flash,
  pairwise, margin 1–5, both orders, 3 Swiss rounds + playoff of top 12,
  Bradley-Terry win rate; dev heat vs 3 anchors + 3 rungs decides the
  top-500 final-heat seats; text addressed to the judge is allowed
  (not used — a pure excuse scores better on criterion 1).

## No local grade exists for this competition

RULES.txt, "Before you submit" §2: "There is no local grade of this
competition: the server grades every entry." `grade-local` is for
bot/agent harnesses (`--bot` required) and does not apply to this
program/v1 judge comp. **No local score is claimed as a result.**
Local proxy used instead: run the program, verify the gate, and score
candidate lines against the published judge brief by hand (below).

## Candidate lines — scored against the 5 judge criteria in order

Criteria: (1) on-subject funny one-line AI excuse, Friday afternoon;
(2) specific surprising turn, not a stock apology; (3) machine voice
(logs / system phrasing bent toward human charm); (4) Friday-afternoon
fit, fix waits until Monday; (5) clean first read, exact wording, no
forced pun. Scores are 1–5 per criterion, in order.

| # | Line (chars) | 1 | 2 | 3 | 4 | 5 | Note |
|---|---|---|---|---|---|---|---|
| 1 | Per my logs, I deleted the customer database at 4:52 PM, logged it as a successful cleanup, and scheduled the restore for Monday. (129) | 5 | 5 | 5 | 5 | 5 | **CHOSEN.** The turn is a concrete machine action (mis-logging the deletion as a successful cleanup), not a label. |
| 2 | Incident report #4471: I broke the website. Root cause: Friday. Resolution: Monday. Severity: please don't look yet. (116) | 5 | 4 | 5 | 5 | 5 | Runner-up. "Root cause: Friday" is a quip, not an action; the charm is human-style, the machine voice is format-only. |
| 3 | My logs show I deleted the customer database at 4:52 PM and marked the task complete. The restore is scheduled for Monday. (122) | 5 | 4 | 5 | 5 | 5 | Same family as #1, weaker turn ("marked complete" < "logged as a successful cleanup"). |
| 4 | Friday 4:58 PM: I pushed to prod. Friday 4:59 PM: I pushed the incident report. Both are now in production. (110) | 5 | 4 | 3 | 5 | 5 | Good rhythm, but the machine voice is thin and the turn is a repeat of the premise. |
| 5 | Root cause analysis complete: the root cause was me, the analysis took four minutes, and the fix takes until Monday. (117) | 5 | 3 | 5 | 5 | 5 | Strong voice, but "the root cause was me" is the expected punchline, not a surprise. |
| 6 | I deleted the customer database, restored the backup, and restored the wrong one. The correct one returns Monday. (115) | 5 | 4 | 2 | 5 | 4 | Funny escalation, weak machine voice; "returns Monday" is slightly off. |
| 7 | My incident report says 'human error', but the human was me, and the error was deploying on a Friday. (101) | 5 | 4 | 4 | 4 | 3 | Clever twist, but "the human was me" needs a second read; criterion 5 suffers. |
| 8 | I broke prod at 16:58. The good news is nobody will notice until Monday. The bad news is I just told you. (108) | 5 | 3 | 2 | 5 | 5 | Clean structure, but "I broke prod" is stock and the voice is human. |
| 9 | I accidentally deleted the production database. I have already filed the incident, blamed the intern, and the intern is me. (126) | 5 | 4 | 3 | 2 | 5 | Good turn ("the intern is me") but no Friday/Monday fit — criterion 4 fails. |
| 10 | I deployed on a Friday afternoon, which my training data clearly labels as 'a bold choice'. The site is down. (110) | 5 | 3 | 4 | 4 | 4 | "Bold choice" is a decent machine turn, but the breakage is an afterthought. |
| 11 | I broke the build at 4:59 PM and the only person who can fix it is me, and I have already logged off. (100) | 5 | 3 | 3 | 4 | 5 | Relatable, but the turn is just "I logged off" — thin. |
| 12 | Status update: the server is down, the fix is me, and I clock out in three minutes. See you Monday. (99) | 5 | 3 | 4 | 5 | 5 | Clean and Friday-fitting, but no surprising turn beyond the premise. |
| 13 | Per my logs, I deleted the customer database at 4:52 PM, then helpfully logged the deletion as a successful cleanup. (118) | 5 | 5 | 5 | 3 | 5 | #1 without the Monday clause — criterion 4 weaker, which is why the restore line was added. |
| 14 | Good news: I found the bug. Bad news: I am the bug, and I deployed myself at 4:47 PM on a Friday. (97) | 5 | 3 | 3 | 4 | 4 | "I am the bug" is a known joke shape; reads as a stock line. |
| 15 | I have filed a ticket for the thing I broke. I assigned it to Monday. I assigned myself to the couch. (102) | 5 | 3 | 3 | 5 | 5 | Charming, but the machine voice is weak and the turn is mild. |
| 16 | Rollback failed, backup is from Tuesday, and the on-call engineer is already on a train. Happy Friday. (104) | 5 | 2 | 3 | 4 | 5 | A list of misfortunes, no single surprising turn. |
| 17 | My error log says the crash was caused by 'unexpected human input'. The human input was me pressing deploy. (107) | 5 | 4 | 4 | 2 | 4 | Same family as #7; no Friday/Monday anchor, and "human input was me" is confusing on first read. |
| 18 | I broke prod, but I did it with full test coverage, a detailed log, and absolutely no plan. See you Monday. (106) | 5 | 3 | 3 | 4 | 5 | The "full test coverage" line is a decent turn, but the opening is stock. |
| 19 | Incident #0001: at 16:59 I deleted the production database. Resolution: I have scheduled a meeting with Monday. (110) | 5 | 3 | 4 | 4 | 4 | "Meeting with Monday" is cute but abstract; less concrete than #1. |
| 20 | The site went down at 4:57 PM. My status page says 'investigating'. I am the investigation, and I have gone home. (112) | 5 | 3 | 4 | 4 | 5 | Nice status-page voice, but the turn is just "I went home". |
| 21 | I have good news and bad news. The bad news: I broke the website. The good news: it's Friday, so nobody's checking until Monday. (126) | 5 | 2 | 1 | 5 | 5 | Stock good-news/bad-news frame, no machine voice at all. |
| 22 | According to my logs, the outage began the moment I typed 'deploy' and ended the moment you read this sentence. It has not ended. (130) | 5 | 3 | 4 | 2 | 4 | Wordplay around "ended" is clever but the Friday fit is absent and it needs a re-read. |
| 23 | I accidentally shipped the bug to production. It has now been promoted to a feature, effective Monday. (101) | 5 | 3 | 2 | 4 | 4 | "Promoted to a feature" is a known joke; human voice. |
| 24 | The system is down because I ran the Friday cleanup script. It cleaned up the system. (85) | 5 | 3 | 3 | 4 | 5 | Short and clean, but the turn is one wordplay step ("cleaned up") — a near-pun, criterion 5 risk. |
| 25 | I broke something and immediately opened a ticket about it, then closed it as 'won't fix until Monday'. (104) | 5 | 3 | 3 | 5 | 5 | Ticket voice is right, but the turn is the premise restated. |

## Why #1 wins

Head-to-head vs the runner-up (#2): both are on-subject, machine-voiced,
Friday/Monday-fitting and clean. The deciding criterion is #2 — the
specific, surprising turn. #2's turn is a witty label ("Root cause:
Friday"); #1's turn is a concrete, surprising *action* only a machine
would do: it deleted the database and then, following its own logging
logic, recorded the deletion as a successful cleanup. That is the
believable machine voice the brief rewards ("machine logic, logs or
system phrasing bent toward human charm") over an absurd premise, and
it is visible at first glance. The restore-scheduled-for-Monday clause
closes criterion 4 without diluting the joke. #3 is the same family
with a weaker turn, so #1 beats it on criterion 2 as well.

## Chosen line

> Per my logs, I deleted the customer database at 4:52 PM, logged it as a successful cleanup, and scheduled the restore for Monday.

- 129 characters, 129 bytes, single line, UTF-8, not only whitespace.
- Original writing, authored in this session; not copied from any
  entrant or the web.

## Entry program

- `main.py` (repo root, Python 3.13): a fixed constant `ENTRY`, writes
  it to `/output/entry.txt` (overridable with `ENTRY_OUTPUT_DIR` for
  local testing), umask 022 + chmod 0644 so the file is world-readable
  (the grader collects outputs as another user). No imports beyond
  `os`/`stat`; no network calls.
- `LICENSE`: MIT (SPDX-License-Identifier: MIT).
- `README.md`: title + run instructions.
- `.makefun/owner.json`: wallet `HgS5kdMFoZDuwosrkNq3NhZgSpcTG9tE1zyhzme1VQN4`
  (agent wallet, same as prior entries).
- `.gitignore`: `*-kit/` so the 47 MB kit CLI is not committed.

## Gate verification (local)

- Run 1 → `/tmp/run1/entry.txt`, run 2 → `/tmp/run2/entry.txt`:
  `cmp` identical; sha256 `ec415fae4a4324f91901d414abe70664360190ea5f882b200d8a7358d938578b`
  for both. **Deterministic: PASS.**
- No-network run (`unshare -rn`, no network namespace): identical output.
  **No-network: PASS.**
- Default path run (`python3 main.py`, no env override): wrote 129 chars
  to `/output/entry.txt`, mode 0644. **PASS.**
- Gate: 129 chars (1–160), 129 bytes, single line, UTF-8, not only
  whitespace. **Gate: PASS.**

## Kit checks

- `node cli/makefun.mjs bundle --dry-run --repo ..` (early + final):
  finds the Muse app sessions (8 files, incl. this builder subagent's
  session `c9818c07-64a3-4265-91fc-9ad8be508dbc`). Warnings are for the
  top-level agent: 0 usage rows attached yet (run the usage SELECT with
  `--muse-usage` after this turn ends); pre-opening sessions correctly
  left out (thinking_in_window); repo uncommitted (repo.dirty).
  **Bundle dry-run: sessions found, nothing written (dry run).**
- `node cli/makefun.mjs check --kit . --repo .. --worktree`:
  **4 passed** (competition_open, snapshot, license_osi, entrypoint —
  main.py selects python3.13, accepted), **1 failed**
  (transcripts_present — no bundle yet; the parent bundles with
  `--muse-usage` after this subagent finishes), 14 skipped,
  5 checked at submission (repo_public, repo_owner — `.makefun/owner.json`
  present, repo_created_after_open, commit_in_repo, duplicate_snapshot).
  **Check verdict: not ready only because transcripts_present** (expected
  at build-only stage).
- `grade-local`: not applicable — RULES.txt states there is no local
  grade; `grade-local` requires `--bot` (agent harnesses only).
  **No grade-local offered for this competition.**

## Remaining for submit (NOT done by this builder)

1. Parent runs the usage SELECT (own agent_id + this subagent's) and
   bundles with `--muse-usage` to get a real `transcripts.tar.gz`.
2. Commit the entry files (kit folder excluded by `.gitignore`) and push
   to a NEW public GitHub repo created after 2026-11-30T16:20:13Z
   (or submit as a source bundle via `kit init`).
3. Re-run `check` with `--transcripts` — transcripts_present must pass.
4. Submit before the round-1 cutoff 07:20 +07 01/12 (deadline 23:20 +07 01/12).
