# Quill

A method of formation that produces essays, worked with an agent over a note vault. It carries an essay through seven phases (capture and select, develop, witness the sources, compose and listen, review and adjudicate, verify and hand off, publish and QA) and closes with a colophon. The agent brings ideas, structure, and sentences of its own, as proposals; the witnessing, the wrestling, and the deciding stay with you.

State is kept in layers, so a session can stop and resume cold and the record shows who decided what:

- **A companion note** in your vault, short enough to read on a phone: status, a prose wireframe, and a reading table of the works the essay rests on.
- **An append-only decision record** outside the vault: each decision, directive, source check, and review finding as one entry, with its origin (you, the agent, both, a reviewer and its model, or a source) and the evidence for it. A change of mind is a new entry that supersedes the old one.
- **A working file** beside it, overwritten freely: section directives, candidate material, open questions, source quality, witness batches.
- **Raw transcripts** of every sitting, agents included, copied at milestones with a checksum manifest.

The **colophon** turns that record into a public account of how the essay was made: screened for privacy by several independent agents, dates only, sealed with a fingerprint the page displays, every agent credited by model, and every call yours. The seal proves the record existed, unchanged, by the dates of its independent time stamps; it does not prove when each entry was first written, that the record is complete, or that the essay is true. You answer for its honesty. The method is described at [laytheo.com/instruments/colophon](https://laytheo.com/instruments/colophon/).

## Make it yours

This is a starting point, not an install. It is one person's working method, written for an AI agent, and it is meant to be adapted. Give `SKILL.md` to your own agent and ask it to fit the method to you. Have it interview you first, on two fronts: the technical setup (where your notes live, and what tools it has to read and write them) and the method itself (how you actually keep notes, what you want to remember, what you believe and write from, what you want forming toward, and which parts of this practice fit you and which do not). Then let it rewrite the skill around your answers.

Once it is yours, bring a spark, a named essay, or a half-finished draft.

## What it assumes

- A markdown vault (Obsidian or similar) organized by the [Ontological Type System](https://laytheo.com/instruments/ontological-type-system), with a note tool your agent can call, for example an MCP server over your vault.
- The works your essays rest on, in a collection your agent can read, so quotations come from the text.
- A style guide note of your own, and optionally an editorial direction note. Without them the skill falls back to a short set of defaults.
- A publishing workflow of your own for the final phase; this skill hands off to it and does not replace it.
- A private place outside the vault for each essay's decision record and working file (a folder under version control works well), and access to your session transcripts. A small script to append to, query, and check the record is worth having your agent write.
- The `witness` skill, which Quill calls in the Witness phase and at wrap-up.

## License

CC BY 4.0, per the repository's [LICENSING.md](../../LICENSING.md). Attribute as: *Quill, by Laytheo (https://laytheo.com), licensed under CC BY 4.0.*
