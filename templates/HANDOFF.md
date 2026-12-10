# Handoffs

There are two ways to hand a workspace to a new Maestro. Either way, everything the successor inherits starts
UNVERIFIED: it checks each item against the sources the workspace has (the files, the accounts, and where there is
code, git and what each environment serves) before acting on it, because handover facts go stale within days.

## The rollover

Every working session writes `maestro/rollover/<date>/<its exact session title>.md`, and the Maestro writes
`maestro/HANDOVER-<date>.md`. Each is written for a fresh session with no memory of the writer's, which must be able
to carry on without asking. Made-up data only: no secret, key, token, connection string, account identifier, or any
person's words or details beyond the operator's rulings, which are cited by register number.

### A section's handoff

```markdown
# <session title>: handoff, <date>

## What you own
The surface, the standing grants that apply to it, and the rulings that bind it, by register number.

## Where things are
Every file or folder the work lives in, with its state and status label; where there is code, every branch with its
tip and state, and what each environment serves. Say how and when each was read.

## Unfinished
Each unfinished piece, with the very next step. Where it spends money: "$<spent> of $<ceiling>".

## Waiting on the operator
Each item, in their words where they gave them.

## Traps
What went wrong, or nearly did, and how to avoid it.

## Left on this machine
Worktrees, checkouts, containers, databases, scheduled tasks, logs: each by path, and whose it is.
```

### The Maestro's handover

Rewritten whole, never appended. It opens with three lists, in this order:
1. Dated items, earliest first.
2. The open questions waiting on the operator, as asked, unanswered and undropped.
3. Every answer or ruling given by someone other than the operator (an installer, another session, a relayed
   message), by register number, marked pending the operator's confirmation. It binds the successor as a restriction
   until the operator confirms it.

Then: the ground truth, read from the sources with the time; the order of work and what
each next step waits on; the register's last entry number; whether the workspace governs sensitive information, and
where its "what may leave" table is; each money ceiling with its running count; how the operator is to be spoken to
and what only they may do; every section's handoff by path; what is open with the operator; the Maestro's own calls
the operator has not yet seen; the limits (models, effort, usage); what is switched off and must stay off. Bring the
plan up to the minute in the same commit.

## Takeover from a prompt

Another Maestro drafts the takeover prompt: the same contents as the Maestro's handover above, written as the new
Maestro's first message. The operator reads it and hands it over themselves, by starting the new session with it. The
predecessor stays archived unless the operator says otherwise. The new Maestro records in the register that it took
over from a prompt, and who drafted it.
