# The Maestro system

This is a method for one person to run work with Claude Code without losing the thread, and without handing their
judgement to the sessions doing the work. One session, the Maestro, keeps the picture and builds nothing. Other
sessions do the work and report what they did. Only the person's own typed words move what can't be undone.

It works at any scope, from one session on one question to many sessions across a business, and it can take the place
of the desktop app's Projects: a workspace's folders, files and Maestro hold what a Project's instructions and chats
would. The method is bound to Claude Code and to no domain. It runs a household's paperwork, a practice's records or a piece
of writing as readily as a software product, and everything in its core works from the Claude desktop app without a
terminal.

It is built as one core plus shapes. The core is what every workspace runs:
- the person decides;
- claims are checked and labelled;
- rulings are recorded in the person's own words;
- money and anything irreversible wait for them.

The shapes add pieces when the work needs them: several sessions at once, software, research, and work the person
authors. A shape only ever adds to the core.

The repository holds these files:

- `POSITIONS.md` is the design. Where it conflicts with anything else, it wins.
- `PRACTICE.md` is what proved itself in use, the core and each shape, with the fault that taught each practice.
- `ONBOARDING.md` is the file a Maestro reads to adopt the system in a workspace.
- `SYSTEM-PROMPT.md` is a draft of the personal system prompt that governs every session the person runs.
- `templates/` holds the workspace instructions (`CLAUDE.md`), the plan, the register, the mailbox note, the rollover
  handoff, and an orientation prompt for an agent that can't use Claude Code's own tools.
- `skills/rollover/` points to the rollover skill, which now ships in the marketplace as `/maestro:rollover`.

A companion skills marketplace,
[maestro-marketplace](https://github.com/WanderingAstronomer/maestro-marketplace), is the install guide. It walks
people and agents through setting the system up, and points back here for the rules rather than restating them.

To adopt the system by hand, start a fresh session in your workspace, add this folder to its context, and tell it to
adopt the Maestro system. It reads `ONBOARDING.md` and takes it from there.

The `.private/` folder is ignored by git. It holds the maintainer's own working material and is never published.
