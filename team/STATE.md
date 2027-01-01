# Team state (maintained by Priya Raman, tech lead)

- **Sprint:** none active. Sprint 4 closed (Mon 2026-12-14 to Fri 2026-12-18, 0 merges); standups **PAUSED for the holidays until Mon 2027-01-04** (earlier: Sprint 3 started Mon 2026-11-30; Sprint 1 ran 2026-11-16 to 11-20; Sprint 2 ran 2026-11-23 to 11-27)
- **Workday count:** 31 (Day 31 = Fri 2027-01-01, New Year's Day, paused, no email; Day 30 = Thu 2026-12-31, paused, no email; Day 29 = Wed 2026-12-30, paused, no email; Day 28 = Tue 2026-12-29, paused, no email; Day 27 = Mon 2026-12-28, paused, no email; Day 26 = Fri 2026-12-25, Christmas Day, paused, no email; no runs recorded for 12-23 and 12-24; Day 25 = Tue 2026-12-22, paused, no email; no run recorded for Mon 12-21; Day 24 = Fri 2026-12-18's run, executed late on Sun 2026-12-20, Sprint 4 retro; no run recorded for Thu 12-17; Day 23 = Wed 2026-12-16, silent, no email; Day 22 = Tue 2026-12-15, short nudge; Day 21 = Mon 2026-12-14, Sprint 4 planning, sim resumed; Days 16–20 = 12-07..12-11 paused; Day 1 = Mon 2026-11-16, onboarding; Day 2 = Tue 2026-11-17; Day 3 = Wed 2026-11-18; Day 4 = Thu 2026-11-19; Day 5 = Fri 2026-11-20; Day 6 = Mon 2026-11-23, Sprint 2 planning; Day 7 = Tue 2026-11-24; Day 8 = Wed 2026-11-25; Day 9 = Thu 2026-11-26, US Thanksgiving; Day 10 = Fri 2026-11-27, Sprint 2 retro; Day 11 = Mon 2026-11-30, Sprint 3 planning; Day 12 = Tue 2026-12-01; Day 13 = Wed 2026-12-02; Day 14 = Thu 2026-12-03; Day 15 = Fri 2026-12-04, Sprint 3 retro; Day 16 = Mon 2026-12-07, paused)
- **Julian's level:** mid-level Spring Boot developer (new hire)

## Julian: skill observations

Baseline from PAR-101 (branch `feature/PAR-101-order-service`, commit 3e42b81, pushed Mon evening; verify green, 11 tests):

- Strengths: fast turnaround; clear commit message that explains the *why*; good Spring idioms (records as DTOs, `ResponseEntityExceptionHandler` subclass, `ErrorResponseException` for 404, class-level `@Transactional(readOnly = true)` with write opt-in, mapping inside the tx because open-in-view is off); thorough web-slice tests including malformed JSON, missing field, mass assignment, `verifyNoInteractions`.
- Gaps / nits: pushed a branch but did not open a PR; tests only the failing side of the 255 boundary; asserts on locale-dependent Hibernate Validator messages; problem `type` left as `about:blank`.
- Calibration: stronger than a typical new mid-level. Ramp up: PAR-102 has real edge cases (sort whitelist, tie-break, envelope). Consider a design proposal (PAR-104/PAR-106) or a teammate PR review later this week.

## Things to watch for in PAR-102

- Sort whitelist: no 500 from `PropertyReferenceException`; where does the whitelist live?
- Deterministic ordering (tie-break on `id`) proven by a repo/integration-level test.
- Clamp vs reject justification for `size` > 100; own envelope vs `PagedModel`.
- Does he open a PR this time, and address the PAR-101 nits before merging?

- Day 3 (2026-11-18): no new commits, branches, PR or email replies since Day 2. Too early to read anything into it (PAR-102 is 3–4h on top of PAR-101 nits). If still nothing by Thursday, assign something smaller and ask directly about blockers.

- Day 4 (2026-11-19): still no new commits, branches, PR or email replies (the Wed standup email is still unread). Scoped down as planned: PAR-102 parked (TODO, unassigned); PAR-101 nits 3–4 split into chore PAR-107; the only ask is the PAR-101 merge-ready slice (255 boundary test, open PR, ~1h). Asked him directly about blockers.

- Day 5 (2026-11-20): still no new commits, branches, PR or replies. The Thu standup email *was* read (no UNREAD label), so he is seeing the emails. Sent the Friday retro/1:1: praised the PAR-101 quality, asked for visibility (one-line replies, draft PRs), and acknowledged Priya front-loaded too much. Nothing new assigned; offered a 30-min pair on Monday (reply "pair").

- Day 6 (2026-11-23, Mon): still no new commits, branches, PR or replies (6 workdays since 3e42b81). The Fri retro email was read. Sprint 2 planning: the only commitment is the PAR-101 merge-ready slice; added an optional 30-min warm-up PAR-108 (README troubleshooting) as an *alternative* way back in, not extra work. Short week (US Thanksgiving Thu 11-26).

- Day 7 (2026-11-24, Tue): still no new commits, branches, PR or replies (7 workdays since 3e42b81). The Mon Sprint 2 planning email is still **unread**. Sent a short check-in as planned: no new ticket, no repeat of the full plan.
- Day 8 (2026-11-25, Wed): still no new commits, branches, PR or replies (8 workdays since 3e42b81). Both the Mon and Tue emails are **unread**. Sent a 2-line note only; nothing assigned. Main verify green.
- Day 9 (2026-11-26, Thu, Thanksgiving): still no new commits, branches, PR or replies (9 workdays since 3e42b81). The Mon, Tue and Wed emails are all **unread** (the Fri retro is the last one read). Sent a holiday one-liner only; nothing assigned. Main verify green.
- Day 10 (2026-11-27, Fri, Sprint 2 retro): still no new commits, branches, PR or replies (10 workdays since 3e42b81; `git ls-remote` confirms only `main` + PAR-101). The Nov 18 and Nov 23–26 emails are all unread. Sent a short retro: honest (0 merges in two sprints), warm, asked him to pick an email cadence (daily / weekly / on push; default on push from Mon), and proposed Sprint 3 around PAR-108 only.

- Day 11 (2026-11-30, Mon, Sprint 3 planning): still no new commits, branches, PR or replies (11 workdays since 3e42b81; `git ls-remote` shows only `main` + PAR-101). The Fri retro email **was read** (no UNREAD label) but got no reply and no cadence choice, so the default applies: **email only "on push"** from Tue 12-01. Sent one short Sprint 3 note: PAR-108 is the only commitment, PAR-101 slice optional, pairing offer repeated. Main verify green.

- Day 12 (2026-12-01, Tue): still no new commits, branches, PR or replies (12 workdays since 3e42b81; `git ls-remote` shows only `main` + PAR-101). The Mon Sprint 3 note is **unread**. Per the on-push cadence, **no email sent**. Main verify green.
- Day 13 (2026-12-02, Wed): still no new commits, branches, PR or replies (13 workdays since 3e42b81; remote shows only `main` + PAR-101). Gmail: every [Parcelly] thread in the last 7 days has a single message, and the Mon Sprint 3 note is still **unread**. On-push cadence, so **no email sent**. Main verify green.

- Day 14 (2026-12-03, Thu): still no new commits, branches, PR or replies (14 workdays since 3e42b81; remote shows only `main` + PAR-101). Gmail: every [Parcelly] thread in the last 7 days still has a single message. On-push cadence, so **no email sent**. Main verify green.

- Day 15 (2026-12-04, Fri, Sprint 3 retro): still no new commits, branches, PR or replies (15 workdays since 3e42b81; remote shows only `main` + PAR-101). Gmail: every [Parcelly] thread from the last 10 days has a single message. Sent a short retro: third sprint with 0 merges, PAR-101 quality praised again, **standups paused** until he replies ("back" / "pair" / "change it") or pushes. Sprint 4 not planned. Main verify green.
- **Correction (2026-12-14):** Julian *did* reply on **Wed 2026-12-02** in the Nov 30 thread (id 1a22d8f5df4b15d9): "Let's do the pairing session" and "Where can I find the tickets?". Runs from Days 13–20 missed it (they only checked the latest message per thread). So the silence was partly **discoverability**: he didn't know tickets live in `team/BACKLOG.md`. Lesson for future runs: **always open every [Parcelly] thread with messageCount > 1, and use search `subject:Parcelly newer_than:30d`**.
- Day 21 (2026-12-14, Mon): apologised for missing his reply, explained where tickets live, sent a step-by-step async pairing script (checkpoints) for the PAR-101 merge, and planned Sprint 4 = PAR-101 slice + PAR-108. Main verify green; PAR-101 merges cleanly onto main.
- Week of 2026-12-07 (weekly line): Mon–Fri runs (Days 16–20) saw no new work and no replies. Sim still paused, no email sent (no Fri retro while paused), main verify green.

- Day 24 (Fri 12-18 run, executed Sun 2026-12-20): still no new commits, branches, PR or replies; the 12-14 and 12-15 emails are unread. Sent the Sprint 4 retro: PAR-101 praised, honest about it sitting unmerged since 11-16, owned the 12-day reply delay, paused until 01-04, invited him to change the format or stop. Main verify green; PAR-101 still merges cleanly.

## Taught so far

- Day 1: project layout, local run with Docker Compose, Flyway migration rules, branch naming.
- Reading: RFC 9457 Problem Details + Spring's `ProblemDetail` / `ErrorResponse`.
- Day 2: boundary testing (test both sides), locale-independent assertions (error codes vs default messages), stable problem `type` URIs; thinking prompts on input trimming and `server.forward-headers-strategy` for `Location` behind a load balancer.
- Reading: Spring Data "Web support" (`PagedModel`, `pageSerializationMode = VIA_DTO`).
- Day 3: suggested slicing PAR-102 into four pushes (defaults+envelope, size/page bounds, sort whitelist, tie-break `@DataJpaTest`); encouraged draft PRs.

## Open threads

- 2026-12-20 (Sun, late Friday run): **SIM PAUSED UNTIL MON 2027-01-04.** Until then, each run: check remote refs and Gmail (`subject:Parcelly newer_than:30d`, open every thread with messageCount > 1). With no activity, **send no email** and add one JOURNAL line. Any push, PR or reply: respond promptly and resume. **Mon 01-04: one short check-in email** (promised), restarting with the PAR-101 slice only. If that also gets no response, stay paused with no further emails. If he replies "weekly", "smaller tickets" or "stop", honour it.

- 2026-12-16 (Wed): silent again (no push, no reply; the Mon and Tue emails are unread). No email sent. Thu 12-17: same rule (JOURNAL line only unless there's activity). **Fri 12-18: short Sprint 4 retro email regardless.** If Sprint 4 closes with 0 activity, pause the standups again over the holidays, offer to restart in January, and keep it warm. Any push/PR/reply → review promptly and generously.

- 2026-12-15 (Tue): no new work, no reply, and the Mon 12-14 email is **unread**. Sent a short nudge (BACKLOG link + Sprint 4 recap), nothing new assigned. Wed 12-16: if still silent, add a JOURNAL line only and **send no email** (two in a row unread is enough). Any push/PR/reply → review promptly and generously. Fri 12-18: short Sprint 4 retro regardless.

- 2026-12-14 (Mon): **SIM RESUMED, daily emails again.** Waiting on PAR-101 pairing checkpoints (verify green after merging main, PR link). Next runs: check *all* [Parcelly] threads (incl. replies under older subjects). Answer checkpoint replies first. Review the PR promptly (approve if the 255 test is in and verify is green). PAR-108 next, then PAR-102. If silent Tue/Wed, send a short nudge that links BACKLOG.md and don't pile on. Fri 12-18: Sprint 4 retro.

- 2026-12-04 (Fri): **SIM PAUSED.** Sprint 3 retro sent and standups paused; no Sprint 4 planned. Next runs: check remote refs + Gmail. If there's no activity, **send no email**. Add one JOURNAL line, and don't keep appending STATE lines every day (a weekly line is enough). On a reply of "back": restart with PAR-108 as the sole commitment. On "pair": give a concrete 30-min agenda to open the PAR-101 PR. On "change it": honour what he asks. On a push or PR: review it promptly and generously and resume normal standups.

- 2026-12-03 (Thu): silent day, no email. **Fri 12-04: short Sprint 3 retro email regardless.** Sprint 3 is closing with 0 activity, so keep it very short and warm, and suggest pausing the standups until he replies (don't plan Sprint 4 into silence). Any branch/PR/reply before then → review promptly and generously.

- 2026-12-02 (Wed): silent day, no email. Thu 12-03: email only on activity. Fri 12-04: short Sprint 3 retro regardless. If Sprint 3 closes with 0 activity, suggest pausing the standups until he replies (don't plan Sprint 4 into silence).

- 2026-12-01 (Tue): silent day, no email (on-push cadence). Same plan for Wed 12-02 and Thu 12-03: email only on activity. Fri 12-04: short Sprint 3 retro email regardless; if still nothing, suggest pausing the standups until he replies.

- 2026-11-30 (Mon): Sprint 3 note sent; cadence is now **on push**. Tue–Thu runs: if there is no new branch, PR or reply, **don't send an email**. Just append a JOURNAL line (and a STATE line) and push. If there's any activity, review it promptly and generously and email (PAR-108: approve if the commands were verified and verify is green; PAR-101: approve once the 255 test is in). Fri 12-04: short Sprint 3 retro email regardless. If Sprint 3 also closes with no activity, the retro should be very short and suggest pausing the sim/standups until he replies, rather than continuing weekly planning into silence.

- 2026-11-27 (Fri): retro sent. **Mon 11-30 = Sprint 3 planning.** If he replied with a cadence, honour it. If no reply: switch to "on push" — send one short Monday planning note (PAR-108 as the only commitment), then skip daily emails on days with no new activity (still update JOURNAL each run). Any branch/PR/reply → review promptly and generously (PAR-108: approve if commands verified + verify green; PAR-101: approve once the 255 test is in).

- 2026-11-26 (Thu, Thanksgiving): holiday one-liner sent. **Fri 11-27 = Sprint 2 retro.** Keep it short, warm and honest: 0 merges in two sprints, and the emails since Monday are unread. Ask directly whether the daily email cadence/format works for him (e.g. weekly digest, or one email only when there's something to act on). Propose Sprint 3 around ONE fresh small ticket (PAR-108 or PAR-107), not the stale PAR-101 ask. If work or a reply appears, review it promptly and generously.

- 2026-11-25 (Wed): 2-line note sent, nothing assigned. Thu 11-26 is Thanksgiving: skip the email (or one line at most). Fri 11-27: brief retro (honest, warm, short). If still no activity, propose Sprint 3 around a fresh small self-contained ticket (e.g. PAR-108 or PAR-107) instead of the stale PAR-101 ask, and consider asking whether the daily cadence/email format works for him.

- 2026-11-24 (Tue): short check-in sent, nothing assigned. Next run (Wed 11-25): if a PAR-101/PAR-108 branch or PR or a reply appears, review it promptly and generously. If still silent, a one- or two-line note at most (or skip the email). Thu 11-26 is Thanksgiving: skip or send a one-liner. Fri 11-27: brief retro. If there's still no activity by then, frame Sprint 3 around a fresh, small, self-contained ticket instead of the stale PAR-101 ask.

- 2026-11-23 (Mon): Sprint 2 planning sent. Next run (Tue 11-24): if a PAR-101 or PAR-108 PR/branch appears, review it promptly and generously (approve PAR-101 if the 255 test is in and verify is green). If he replied "pair", acknowledge with a concrete agenda. If still silent: keep it to a 3-line check-in, assign nothing, and don't repeat the full plan. Treat Thu 11-26/Fri 11-27 as holiday-light (Thu: skip or one-liner; Fri: brief retro).

- 2026-11-20 (Fri): retro sent, no new ticket. **Mon 2026-11-23 = Sprint 2 planning.** If a PAR-101 PR or reply exists: review it, then plan Sprint 2 (PAR-107 small chore + PAR-102). If he replied "pair": acknowledge it and give one tiny, concrete pairing agenda (open the PAR-101 PR together). If still silent after 5 workdays: roll PAR-101 into Sprint 2 as the only commitment and keep the tone warm; consider a very small, self-contained starter (e.g. a 30-min README/run-locally fix) to rebuild momentum. Don't pile on.

- 2026-11-19: waiting for a blocker reply and a PAR-101 PR. Fri 2026-11-20 run: if a PR exists, review it (approve if the boundary test is in and the build is green) and reassign PAR-102. If still silent, send a short, warm Friday 1:1/retro note, assign nothing new, and offer to pair. Don't escalate tone.

- 2026-11-18: check-in email sent, no new ticket. Next run: if he still has no activity, offer a smaller ticket and ask what's blocking him; if PAR-101 PR appears, review the nit fixes.

- 2026-11-17: the 08:48 standup run could not build (Maven Central 403) or push (repo not authorized); it emailed team notes as a patch. The 09:30 run had full access: verified PAR-101 green and pushed these notes directly. Julian should NOT apply the patch.
- PAR-101 waiting on Julian: open PR, fix 4 nits, answer 3 thinking questions (trim, forward headers, Postgres chore/README), then self-merge.
- Julian's Day 1 question ("I don't see that branch in the remote") answered: he creates the branch himself.

- Repo access: earlier runs (Nov 11, Nov 12, Nov 16 morning) could not push to `main`. The Day 1 scaffold landed on 2026-11-16 (afternoon run).
- `gh` CLI not available to the sim, so tickets live in BACKLOG.md and reviews go out by email for now.
- Starter controller exposes the `Order` entity directly and has no validation. That's on purpose; PAR-101 fixes it.
- Security is wide open on `/api/**` (PAR-104).
- Tests are named `*Test` because only Surefire is configured; Failsafe/`*IT` comes with Testcontainers (PAR-105).
