---
name: rollover
description: Roll a Maestro-run workspace over to a whole new set of sessions. Run by the operator inside the Maestro's session ("/rollover"). Every session writes its own handoff, the Maestro writes its own, the old sessions are archived, and a new Maestro is started that verifies what it inherits and stands up a desk (if the workspace runs one) and the sessions the immediate work needs.
---

# Rollover: hand the workspace to a new set of sessions

Copy this folder into the workspace's `.claude/skills/rollover/`, and replace each `<...>` with the workspace's own
names. The operator runs it, typed in the Maestro's own session. Their typing it is their word for the whole piece:
collecting handoffs, archiving this workspace's sessions, and starting the new Maestro. It is not a word for anything
else. Nothing lands, deploys or is deleted by a rollover.

The other way to hand over is a takeover from a prompt: another Maestro drafts the takeover prompt, the operator
hands it over by starting the new session with it, and the predecessor stays archived unless the operator says
otherwise. `templates/HANDOFF.md` describes both.

## Before anything: is this a safe moment?

Read the clock and the week's usage. Then check, and tell the operator in two or three lines:

- Is an irreversible act in flight (a landing, a deploy, a publish, a send)? If so, stop and say so; the rollover
  waits for it to finish.
- Which sessions are working right now, and on what? A session mid-piece finishes or saves its piece first.
- What the work's state is, read from the sources this workspace has: its files and accounts, and where there is
  code, git and what each environment serves.

If the moment is bad, say why and stop. If it is fine, go on without asking again.

## Step 1: every session writes its own handoff

List the linked sessions. To each one that has done work since the last rollover, send one message:

> Rollover: stop at the next clean point (save or commit what is finished; stop your runs; remove your throwaway
> databases and containers). Write your handoff to `maestro/rollover/<date>/<your exact session title>.md` in the
> form of the Maestro system's `templates/HANDOFF.md`, then end your turn. Made-up data only.

The standing sections are asked the same and add their standing state files. Where the workspace has a desk, its
handoff carries the operator's standing preferences and every open thread with them.

Wait for the files; do not poll, since the app tells the Maestro when its sessions go idle. Check that every asked
session wrote one and that each says where its work is, and check two or three of those claims against the sources
yourself. Ask again, once, for anything missing.

## Step 2: the Maestro writes its own handover

Write `maestro/HANDOVER-<date>.md` in the form of `templates/HANDOFF.md`, bring `maestro/PLAN.md` up to the minute,
and commit the register, the plan, the handover and the handoffs. A push, if the records have a remote, belongs to
the owner of pushing, after its key scan.

## Step 3: archive this workspace's sessions

Archive every linked session of this workspace except the Maestro itself, after its handoff exists and nothing of
its is running. Archiving deletes nothing. Never touch a session of another workspace. Leave worktrees and branches
where they are; the handoffs name them. Record in the register which sessions were archived.

## Step 4: start the new Maestro

Start one fresh session in the workspace, titled `Maestro (<workspace>)`; the old one is renamed with `, retired
<date>` added first. It runs on the most capable model at the effort the operator last set for the Maestro; the
sessions it starts run on a capable model at medium effort unless the operator has said otherwise. The app starts a
session only on a turn the operator began; if it refuses, write the brief to
`maestro/rollover/<date>/NEW-MAESTRO-BRIEF.md` and tell the operator it starts on their next typed word. Its brief:

> You are the new Maestro of the workspace at `<workspace folder>`. Read, in this order: `CLAUDE.md`; the Maestro
> system's `ONBOARDING.md`, `POSITIONS.md` and `PRACTICE.md`; `maestro/HANDOVER-<date>.md`; `maestro/PLAN.md`; the
> register from the handover's starting number on; every file in `maestro/rollover/<date>/`. Everything you inherit
> is UNVERIFIED until you have checked it against the sources this workspace has (its files and accounts, and where
> there is code, git and what each environment serves). Put your session id at the head of the plan. Then, on the
> operator's approved plan, stand up a desk from the old desk's handoff only if the workspace runs one, start the
> standing sections only on need, each from its handoff, and builders only for approved pieces, one writer per set
> of files. Tell the operator in two sentences what you started and what waits on them. From then on your own work
> is housekeeping (the register, the plan, cleanup); you build and solve nothing.

The old Maestro tells the operator the new Maestro's link in one line and ends its turn. It stays unarchived until
the new Maestro confirms it has read the handover.

## What a rollover never does

- It never lands, pushes `main`, tags, releases, deploys, publishes, sends outward, runs a migration or deletes a
  branch, worktree, file or database of anyone else's.
- It never carries a secret, an account identifier or a person's words or details into a handoff, a brief or a
  message.
- It never restarts a paused piece of work: a pause ends only on the operator's word.
- It never turns on a timed check, and never polls.
- It never changes the app's permission or safety settings.
