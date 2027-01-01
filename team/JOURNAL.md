# Team journal

## 2026-11-16 (Monday): Day 1, onboarding / Sprint 1 planning

- **Context:** Earlier runs on Nov 11, Nov 12 and this morning were blocked by missing push access. This afternoon's run scaffolded the repo.
- **Scaffolded:** Spring Boot 3.5.7 / Java 21 starter with a Maven wrapper; `Order` entity, repository and controller; Flyway `V1__create_orders.sql`; temporary open `SecurityConfig`; `OrderControllerTest` (2 tests, H2); `compose.yaml` for Postgres; README. `./mvnw -B verify` green.
- **Julian's work reviewed:** none yet (Day 1).
- **Assigned:** PAR-101 (DTOs + validation + ProblemDetail + service layer). Chore: run the app locally against Postgres. Reading: RFC 9457 / Spring `ProblemDetail`.
- **Emails from Julian:** none found in Gmail.
- **Feedback summary:** n/a.

## 2026-11-17 (Tuesday): Day 2

- **Julian's work reviewed:** PAR-101 on `feature/PAR-101-order-service` (3e42b81). No PR opened. `./mvnw -B verify` green on this run (11 tests: 7 web slice, 2 service, 2 full-context). Verdict: approve with nits (open PR; 255 boundary test; locale-independent assertions; problem `type` URIs). Thinking questions: trimming, `Location` behind the LB, Postgres chore/README.
- **Emails from Julian:** one reply on Nov 16 ("I don't see that branch in the remote"), answered: the ticket's branch name is one he creates.
- **Assigned:** PAR-102 (pagination + sort whitelist + tie-break + envelope). Reading: Spring Data web support / `PagedModel`.
- **Infra:** the 08:48 run sent the standup email but could not build or push, and attached these notes as a patch. The 09:30 run verified the build, pushed the notes to main, and sent a short follow-up telling Julian to ignore the patch.
- **Feedback summary:** strong first submission; habits to build: open PRs, test both sides of boundaries.

## 2026-11-18 (Wednesday): Day 3

- **Julian's work reviewed:** none new. `feature/PAR-101-order-service` still at 3e42b81, no PR, no PAR-102 branch on the remote. Main `./mvnw -B verify` green.
- **Emails from Julian:** none since the Nov 16 branch question.
- **Assigned:** nothing new, on purpose. He still has PAR-101 nits + PR and PAR-102. Sent a kind check-in with a suggested 4-step slicing of PAR-102 and an invitation to raise blockers.
- **Feedback summary:** n/a (no new work).

## 2026-11-19 (Thursday): Day 4

- **Julian's work reviewed:** none new. `feature/PAR-101-order-service` still at 3e42b81, no PR, no PAR-102 branch. Main `./mvnw -B verify` green.
- **Emails from Julian:** none. The Wed standup email is still unread.
- **Assigned:** scoped down. PAR-102 parked back to TODO; PAR-101 nits 3–4 split into PAR-107. Only ask: the PAR-101 merge-ready slice (255-char boundary test + open PR, ~1h). Asked directly and kindly what's blocking him.
- **Feedback summary:** n/a (no new work).

## 2026-11-20 (Friday): Day 5, Sprint 1 retro

- **Julian's work reviewed:** none new. `feature/PAR-101-order-service` still at 3e42b81, no PR, no other branches. Main `./mvnw -B verify` green.
- **Emails from Julian:** none. The Thu standup email has been read but got no reply.
- **Assigned:** nothing new. PAR-101 merge-ready slice (255-char test + PR) stays open and carries into Sprint 2.
- **Retro / 1:1:** strong day-one quality on PAR-101; the growth area is visibility (short replies, early draft PRs); Priya owned the overloaded first days. Offered a 30-min pair on Monday.
- **Sprint 1 outcome:** 0 tickets merged (PAR-101 code done but never PR'd). Velocity is not representative yet.

## 2026-11-23 (Monday): Day 6, Sprint 2 planning

- **Julian's work reviewed:** none new. `feature/PAR-101-order-service` still at 3e42b81, no PR, no other branches (`git fetch --all --prune`; `gh` not installed). Main `./mvnw -B verify` green.
- **Emails from Julian:** none. The Fri retro email was read, no reply, no "pair".
- **Sprint 2 plan:** short week (Thanksgiving). Only commitment: the PAR-101 merge-ready slice (255-char → 201 test + open PR). New optional warm-up PAR-108 (README troubleshooting, ~30 min), offered as an alternative way back in. PAR-102 moved to Sprint 3 with Marcus's OK; PAR-107 stays in backlog.
- **Feedback summary:** n/a (no new work). Tone kept warm; repeated the pairing offer.

## 2026-11-24 (Tuesday): Day 7

- **Julian's work reviewed:** none new. `feature/PAR-101-order-service` still at 3e42b81, no PR, no other branches (`git fetch --all --prune`; `gh` not installed). Main `./mvnw -B verify` green.
- **Emails from Julian:** none. The Mon Sprint 2 planning email is still unread.
- **Assigned:** nothing new. Sent a short check-in: PAR-101 slice or PAR-108 if he has time, reply "pair" or "busy" if blocked, light week for Thanksgiving.
- **Feedback summary:** n/a (no new work).

## 2026-11-25 (Wednesday): Day 8

- **Julian's work reviewed:** none new. `feature/PAR-101-order-service` still at 3e42b81, no PR, no other branches (`git fetch --all --prune`; `gh` not installed). Main `./mvnw -B verify` green.
- **Emails from Julian:** none. The Mon and Tue standup emails are both unread.
- **Assigned:** nothing new. Sent a 2-line note (PAR-101 slice or PAR-108 whenever; one-word reply if blocked; retro on Friday).
- **Feedback summary:** n/a (no new work).

## 2026-11-26 (Thursday): Day 9, US Thanksgiving

- **Julian's work reviewed:** none new. `feature/PAR-101-order-service` still at 3e42b81, no PR, no other branches (`git fetch --all --prune`; `gh` not installed). Main `./mvnw -B verify` green.
- **Emails from Julian:** none. The Mon, Tue and Wed standup emails are all unread.
- **Assigned:** nothing (holiday). Sent a one-line holiday note; Sprint 2 retro tomorrow.
- **Feedback summary:** n/a (no new work).

## 2026-11-27 (Friday): Day 10, Sprint 2 retro

- **Julian's work reviewed:** none new. Remote has only `main` and `feature/PAR-101-order-service` (3e42b81), no PR (`gh` not installed; first `git fetch` hit a DNS timeout, `git ls-remote` then succeeded). Main `./mvnw -B verify` green.
- **Emails from Julian:** none. All standup emails since Mon 11-23 are unread.
- **Retro:** PAR-101 quality praised; honest note that two sprints closed with 0 merges; asked him to pick an email cadence (daily / weekly / on push, default on push from Mon).
- **Sprint 3 proposal:** PAR-108 (README troubleshooting, ~30 min) as the sole commitment; PAR-101 slice optional.
- **Feedback summary:** n/a (no new work).

## 2026-11-30 (Monday): Day 11, Sprint 3 planning

- **Julian's work reviewed:** none new. Remote has only `main` and `feature/PAR-101-order-service` (3e42b81), no PR (`gh` not installed; `git ls-remote` used). Main `./mvnw -B verify` green.
- **Emails from Julian:** none. The Fri retro email was read, but there was no reply and no cadence choice.
- **Sprint 3 plan:** PAR-108 (README troubleshooting, ~30 min) is the sole commitment; PAR-101 slice optional. The default cadence now applies: emails only on activity, plus the Friday retro.
- **Feedback summary:** n/a (no new work). Sent a short, warm planning note and repeated the pairing offer.

## 2026-12-01 (Tuesday): Day 12

- **Julian's work reviewed:** none new. Remote has only `main` and `feature/PAR-101-order-service` (3e42b81), no PR (`gh` not installed; `git ls-remote` used). Main `./mvnw -B verify` green.
- **Emails from Julian:** none. The Mon Sprint 3 planning email is unread.
- **Assigned:** nothing new. PAR-108 remains the sole Sprint 3 commitment.
- **Email:** none sent (on-push cadence: no activity, no email).
- **Feedback summary:** n/a (no new work).

## 2026-12-02 (Wednesday): Day 13

- **Julian's work reviewed:** none new. Remote has only `main` and `feature/PAR-101-order-service` (3e42b81), no PR (`gh` not installed; `git fetch --all --prune` used). Main `./mvnw -B verify` green.
- **Emails from Julian:** none. The Mon Sprint 3 planning email is still unread.
- **Assigned:** nothing new. PAR-108 remains the sole Sprint 3 commitment.
- **Email:** none sent (on-push cadence: no activity, no email).
- **Feedback summary:** n/a (no new work).

## 2026-12-03 (Thursday): Day 14

- **Julian's work reviewed:** none new. Remote has only `main` and `feature/PAR-101-order-service` (3e42b81), no PR (`gh` not installed; `git fetch --all --prune` used). Main `./mvnw -B verify` green.
- **Emails from Julian:** none. Every [Parcelly] thread from the last 7 days has a single message.
- **Assigned:** nothing new. PAR-108 remains the sole Sprint 3 commitment.
- **Email:** none sent (on-push cadence: no activity, no email). Friday retro tomorrow.
- **Feedback summary:** n/a (no new work).

## 2026-12-04 (Friday): Day 15, Sprint 3 retro

- **Julian's work reviewed:** none new. Remote has only `main` and `feature/PAR-101-order-service` (3e42b81), no PR (`gh` not installed; `git ls-remote` used). Main `./mvnw -B verify` green.
- **Emails from Julian:** none. Every [Parcelly] thread from the last 10 days has a single message.
- **Retro:** short and warm. Sprint 3 closed with 0 merges (third sprint in a row); PAR-101 quality acknowledged. **Standups paused**; asked him to reply "back", "pair" or "change it", or just push.
- **Sprint 4:** not planned. PAR-108 is the restart ticket.
- **Feedback summary:** n/a (no new work).

## 2026-12-07 (Monday): Day 16, standups paused

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81), and there's no PR (`gh` not installed; checked with `git ls-remote`). Julian hasn't replied: each [Parcelly] thread from the last 7 days has one message. Main `./mvnw -B verify` is green. Standups are paused, so no email went out and no sprint was planned.

## 2026-12-08 (Tuesday): Day 17, standups paused

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81), and there's no PR (`gh` not installed; checked with `git ls-remote`). Julian hasn't replied: each [Parcelly] thread from the last 7 days has one message. Main `./mvnw -B verify` is green. Standups are paused, so no email went out.

## 2026-12-09 (Wednesday): Day 18, standups paused

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81), and there's no PR (`gh` not installed; checked with `git ls-remote`). Julian hasn't replied: each [Parcelly] thread from the last 14 days has one message. Main `./mvnw -B verify` is green. Standups are paused, so no email went out.

## 2026-12-10 (Thursday): Day 19, standups paused

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81), and there's no PR (`gh` not installed; checked with `git fetch --all --prune`). Julian hasn't replied: each [Parcelly] thread from the last 14 days has one message. Main `./mvnw -B verify` is green. Standups are paused, so no email went out.

## 2026-12-11 (Friday): Day 20, standups paused

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81), and there's no PR (`gh` not installed; checked with `git fetch --all --prune`). Julian hasn't replied: each [Parcelly] thread from the last 21 days has one message. Main `./mvnw -B verify` is green. Standups are paused, so no Friday retro was planned and no email went out.

## 2026-12-14 (Monday): Day 21, Sprint 4 planning, standups resumed

- **Julian's work reviewed:** no new commits. The remote has only `main` and `feature/PAR-101-order-service` (3e42b81), and there's no PR (`gh` not installed; checked with `git fetch --all --prune`). Main `./mvnw -B verify` is green, and PAR-101 merges cleanly onto main (`git merge-tree`).
- **Emails from Julian:** found **two replies from Wed 12-02** in the Nov 30 thread that earlier runs missed: "Let's do the pairing session" and "Where can I find the tickets?".
- **Email sent:** an apology for missing them; an explanation that tickets live in `team/BACKLOG.md` (GitHub link) and in each email; a step-by-step async pairing script with checkpoints to get PAR-101 merged (merge main, verify, add the 255-char → 201 test, open the PR with design notes, self-merge); Sprint 4 = PAR-101 slice + PAR-108.
- **Feedback summary:** n/a (no new code). Process fix: check every thread with replies, not just the latest message.

## 2026-12-15 (Tuesday): Day 22

- **Julian's work reviewed:** none new. The remote has only `main` and `feature/PAR-101-order-service` (3e42b81), and there's no PR (`gh` not installed; checked with `git ls-remote`). Main `./mvnw -B verify` is green.
- **Emails from Julian:** none. Searched `subject:Parcelly newer_than:30d` and opened every multi-message thread; the only replies are the known 12-02 ones. The Mon 12-14 email is unread.
- **Email sent:** a short nudge with the BACKLOG.md link and a two-line Sprint 4 recap (PAR-101 slice, PAR-108). Nothing new assigned.
- **Feedback summary:** n/a (no new work).

## 2026-12-16 (Wednesday): Day 23

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81), and there's no PR (`gh` not installed; checked with `git ls-remote`). Main `./mvnw -B verify` is green. Gmail (`subject:Parcelly newer_than:30d`): no new replies; the only multi-message threads are the known Nov 17 and Nov 30 ones. The Mon 12-14 and Tue 12-15 emails are both unread, so, as planned, **no email went out**. Nothing new assigned. Fri 12-18: short Sprint 4 retro.

## 2026-12-20 (Sunday): Day 24, Sprint 4 retro (Friday 12-18 run, executed late)

- **Julian's work reviewed:** none new. The remote has only `main` and `feature/PAR-101-order-service` (3e42b81); no PR seen from the remote (`gh` not installed, so PRs can't be listed directly). Main `./mvnw -B verify` is green, and PAR-101 still merges cleanly. There is no entry for Thu 12-17.
- **Emails from Julian:** no new replies. The 12-14 and 12-15 emails are unread.
- **Email sent:** Sprint 4 retro. Standups paused until Mon 2027-01-04, with the PAR-101 slice as the restart ticket. Nothing new assigned.
- **Feedback summary:** PAR-101 quality is good; open PRs early. Priya owned the slow reply to the 12-02 pairing request.

## 2026-12-22 (Tuesday): Day 25, standups paused

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81); no PR seen from the remote (`gh` not used, so PRs weren't listed directly). Main `./mvnw -B verify` is green. Gmail (`subject:Parcelly newer_than:21d`): no new replies; the only multi-message thread is the known Nov 30 one, last message 12-02. The 12-14, 12-15 and 12-20 emails are unread. Standups are paused until Mon 2027-01-04, so no email went out and nothing was assigned. There is no entry for Mon 12-21.

## 2026-12-25 (Friday): Day 26, Christmas Day, standups paused

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81); no PR branches seen (`gh` not installed, so PRs weren't listed directly). Main `./mvnw -B verify` is green. Gmail (`subject:Parcelly newer_than:30d`): no new replies; the only multi-message thread is the known Nov 30 one, last message 12-02. The 12-14, 12-15 and 12-20 emails are unread. Standups are paused until Mon 2027-01-04, so no email or Friday retro went out and nothing was assigned. There are no entries for Wed 12-23 or Thu 12-24.

## 2026-12-28 (Monday): Day 27, standups paused

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81); no PR branches seen (`gh` not installed, so PRs weren't listed directly). Main `./mvnw -B verify` is green. Gmail (`subject:Parcelly newer_than:45d`): no new replies; the latest message from Julian is still the 12-02 one in the Nov 30 thread. The 12-14, 12-15 and 12-20 emails are unread. Standups are paused until Mon 2027-01-04, so no email or sprint planning went out and nothing was assigned.

## 2026-12-29 (Tuesday): Day 28, standups paused

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81); no PR branches seen (`gh` not installed, so PRs weren't listed directly). Main `./mvnw -B verify` is green. Gmail (`subject:Parcelly newer_than:45d`): no new replies; the latest message from Julian is still the 12-02 one in the Nov 30 thread. The 12-14, 12-15 and 12-20 emails are unread. Standups are paused until Mon 2027-01-04, so no email went out and nothing was assigned.

## 2026-12-30 (Wednesday): Day 29, standups paused

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81), and `git ls-remote` shows no PR refs. Main `./mvnw -B verify` is green. Gmail (`subject:Parcelly newer_than:30d`): no new replies; the latest message from Julian is still the 12-02 one in the Nov 30 thread. The 12-14, 12-15 and 12-20 emails are unread. Standups are paused until Mon 2027-01-04, so no email went out and nothing was assigned.

## 2026-12-31 (Thursday): Day 30, New Year's Eve, standups paused

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81), and `git ls-remote` shows no PR refs. Main `./mvnw -B verify` is green. Gmail (`subject:Parcelly newer_than:50d`): no new replies; the latest message from Julian is still the 12-02 one in the Nov 30 thread. The 12-14, 12-15 and 12-20 emails are unread. Standups are paused until Mon 2027-01-04, so no email went out and nothing was assigned.

## 2027-01-01 (Friday): Day 31, New Year's Day, standups paused

- No new work: the remote has only `main` and `feature/PAR-101-order-service` (3e42b81), and `git ls-remote` shows no PR refs. Main `./mvnw -B verify` is green. Gmail (`subject:Parcelly newer_than:21d`): no new replies. The 12-14, 12-15 and 12-20 emails are unread. Standups are paused until Mon 2027-01-04, so no email or Friday retro went out and nothing was assigned. Next: the one promised check-in email on Mon 01-04, PAR-101 slice only.
