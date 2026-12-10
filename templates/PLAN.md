# Plan: <workspace>

Kept by the Maestro, session `<session id>` (title "Maestro (<workspace>)", started on <date>). Sections read this
file; only the Maestro writes it. Rewritten, never appended to; git, or the change log where there is no git, is its
history. Last rewritten: <date and time, read from the clock first>. Every ruling is in `maestro/REGISTER.md`; search
it by number.

## Goal

One paragraph: what this workspace is for and what done looks like.

## Ground truth, read <date and time>

One paragraph, read from the sources this workspace has, never from memory or a note: the files and folders that hold
the work, the accounts and services it depends on, and, where there is code, the heads of the main branch and every
open candidate, what each environment serves and at which commit, and the state of the hosted checks. Say what is
wrong and who owns it, and what could not be read.

## Account

This workspace runs under <the Claude account and organisation>. Its skills, plugins and connectors belong to that
account and are present only there.

## Sensitive information and what may leave

This workspace <governs / does not govern> sensitive information (declared at founding, register R<n>). Sensitive
material stays in the git-ignored `sensitive/` folder<; where it may be regulated, that folder holds file names only
until a compliant account exists>.

| What | May leave in | Never leaves in |
|---|---|---|
| <for example: invented examples> | answers, briefs, commits, other workspaces | |
| <for example: customer names> | answers to the operator | briefs, commits, artifacts, other workspaces |
| Secrets, keys, account identifiers | nothing | everything |

A widening for one exchange is quoted in that exchange's register entry and lapses with it.

## Money

Leave this out if nothing here spends money. No amount is the Maestro's own call: each piece that can spend or extend
money has a ceiling the operator named in their own words. An overrun is reported as an overrun.

| Piece | Ceiling, in the operator's words | Spent, read <date> |
|---|---|---|
| <piece> | "<their words>" (R<n>) | $<spent> of $<ceiling> |

## The order of work

In dependency order, by name, each saying what it waits on and whether it is a form (an enduring function) or an
idea (a bounded work order). Where the order lives on a tracker, this section says only what the tracker does not.

## The sessions

One line per running session, each passing the one-sentence test: its title, what it holds (files, or a branch where
there is code), why now, and "started on <date>". Write each line so it stays true after the session ends, or update
it in the same commit as the register entry that ends it. Standing sections first, where the workspace has them: the
desk, the owner of each kind of irreversible act, the tracker steward.

## Unverified, on the operator's word (optional)

Each fact the Maestro cannot see for itself, as the operator stated it, with the date and what would reopen it.

## What waits on the operator

Each item by name, in the order it should be done, saying exactly what their word or their hands would do. Where
there is a desk, errands only their hands can do are also on the desk's page.

## The Maestro's own calls not yet seen by the operator

Each call, with its reason. None of them narrows a ruling of the operator's.
