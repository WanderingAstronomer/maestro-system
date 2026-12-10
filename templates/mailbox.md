# Mailbox convention

The mailbox is `maestro/mailbox/` at the workspace root, ignored by git. Each section session owns one file there,
named after its session title exactly, for example `maestro/mailbox/Survey analysis.md`. Windows forbids a colon in a
file name (the write silently goes nowhere), so a title with a colon drops it or replaces it with " -": the session
"Billing: refund reasons" writes `maestro/mailbox/Billing refund reasons.md` or
`maestro/mailbox/Billing - refund reasons.md`, and the Maestro reads either. A session in a worktree that cannot
write here writes the same note to the session group's shared notes folder, and the Maestro reads both places.

A section writes its file when it finishes or when it needs something, then ends its turn. When the note holds a
Need addressed to the Maestro, or a DECISION, the section sends the Maestro one short line saying only that its
mailbox has changed; otherwise it sends nothing, and never an acknowledgement or a progress line. While a section is
working it has no file. The Maestro deletes a file after acting on it, so the directory shows only what is waiting.

Every note opens with a dated heading, and a newer note replaces an older one rather than sitting beside it. A note
holds four parts, any of which may be empty. It is written for a reader with none of the section's context: every
file by its path (and, where there is code, every commit by its hash and every test by its name), every claim with
its status label, every "verified" naming who checked what, and what was not checked.

```markdown
# <session title>, <date and time>

## State
One line: finished, blocked, or needs a decision. What is finished and where it is, each claim with its label
(for example "in the product / test only / not proven"). Where the piece spends money: "$<spent> of $<ceiling>",
and "OVERRUN" if it is over.

## Needs
What the section needs from the Maestro or the operator, and why, one line each, addressed to one of them.

## Decisions
Only decisions the operator settled inside this session, in their words, so the Maestro records them.
- DECISION: "<the operator's words, whole>". Kind: fact, rule, preference or lean. Settled <date>.

## Notes
What the Maestro should know that fits none of the above: what was found already done, what was left out and why,
traps, and anything left on the machine.
```

Sections may still ask the operator directly with the question tool when only the operator can answer. "Talk to
Maestro" sends the matter back to the Maestro through this mailbox. A section whose messages the app has paused
writes what it would have sent here and asks the operator to type in its session; no other session relays for it.
