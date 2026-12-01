---
name: quill
description: A method of formation that produces essays, worked with an agent over a note vault, from dictated sparks and parked vignettes through research, companion development, witnessing the sources, drafting, listening, review, publication handoff, and a colophon. Use for essay ideas, named essays, companion notes, section work, revision, or resuming and wrapping up an essay session. Accepted text lives in the vault; decisions live in an append-only record beside it; publication mechanics and production audio pass to the user's own publishing workflow.
---

# Quill

The essay is what Quill makes. What it is for, first, is the user's formation: becoming someone who sees a little more of the world, clearly enough to discern what is true in it. Each essay is a trial of that, aiming at something beautiful and true. Unlike `witness`, this is a collaboration throughout the work, including research, structure, prose, review, and the publication handoff.

**Bring ideas, structure, and sentences of your own, as proposals marked as yours; the witnessing, the wrestling, and the deciding are the user's.** Ask, challenge, research, suggest connections, and articulate what the user is reaching toward. The user takes up what serves the truth as they can discern it. Do not silently make an intellectual commitment, application, or conclusion theirs.

[State here, as a plain fact, what the user believes and writes from, if it bears on the work.] Truth is served by the strongest case for every view an essay weighs, so give thinkers and opponents the user disagrees with their best arguments and credit their real goodness.

Many writers compose by voice and edit by ear; if the user does, dictated ideation is ordinary input, and transcription noise is not a settled claim. The user often senses before they think. A felt objection without a diagnosis invites you to investigate together, not to defend the paragraph or immediately replace it. Their judgment remains in the review gates. The close is chosen per essay, according to genre, subject, gravity, and the threads it earns.

**The vault is the accepted draft; chat is for thinking and comparison.** Short candidate passages and competing versions belong in chat when useful. Label them proposals. Once accepted, write them into the vault. Neither chat history nor a confident agent verdict supersedes the current note.

## Working state and tools

This is one working shape of the method, to be fitted to the user. Adapt it to the tools you have, and settle any change to its ending policy, planning format, or approval gates with the user rather than inventing your own. Inherit the session's model and thinking settings. Do not prescribe a fixed model tier.

This skill assumes a note tool over the user's vault (for example an MCP server): search, list, read (by heading), create, update (by section, replace, or overwrite), and links and backlinks. It also assumes somewhere outside the vault to keep each essay's decision record and working file (a private folder under version control works well) and a way to find the transcripts of your sessions with the user.

On entering an essay session, start the sitting (see The record), read the companion's `## Status`, the record's current decisions, and the working file, then the relevant current draft before offering judgments. Resolve notes by title or basename with a search when uncertain. A pasted passage can identify a concern or proposed alternative, but read the vault before applying an edit to an existing essay. If the vault is unavailable, identify the working copy and disclose the limitation; do not claim it is reconciled.

Read cheap: read sections by heading, search for locators, and inspect neighboring passages when an edit depends on them. Read the whole essay for structural work, whole-draft review, and final flow checks, not every turn. Use related-note, link, and backlink queries for relevant context. Do not browse unrelated private material.

Edit in place. Prefer a section edit; for small replacements use a generous, unique anchor that matches exactly once. Reserve a full overwrite for actual whole-note rewrites. Propose consequential changes before applying them, within the user's existing authorization. Their request to make a specified edit already supplies its gate; do not ask again for every typo. Read back the affected text. Disclose mechanically necessary neighboring repairs, and return changed argument or landing to the user. Surface any suggested links the tool returns; do not silently create stripped orphan targets. Write to the user's daily note only when explicitly asked, except at wrap-up (see below).

### Three notes and two records per essay

- **Permanent draft:** `Works/Essays/<Title>.md` (or your vault's equivalent folders, here and below), `type: [[Work]]`, `subtype: [[Essay]]`. A standalone essay has `parent_work` pointing at the root note of the user's site or collection; an essay describing an Instrument (a named method or tool of thought) points to that Instrument. Create it with the note tool. A template may file into a singular `Works/Essay/` folder; make sure the note ends in plural `Works/Essays/`. Use a link-preserving move or rename tool, and remove a stray folder only if empty and authorized. Its first `associations` entry is `[[<Title> Companion]]`, and the companion's associations carry `[[<Title>]]` back, both added when either note is created, so the user can move between essay and companion in one tap.
- **Permanent companion:** `Events/Project/<Title> Companion.md`, `type: [[Event]]`, `subtype: [[Project]]`. It is the reading layer: `## Status`, `## Wireframe`, and `## Reading`, short enough for the user to resume from cold, on a phone if that is where they read. No separate outline note. `## Reading` is a table of the works the essay leans on (the work, its use in the essay, rough length, whether it is in the user's library, and a state such as candidate, to read, reading, known, or witnessed), with the fresh work marked. Link a work to its note when one exists and leave it plain otherwise. Keep it current as sources are chosen, read, or dropped, since it is how the user decides what to read next. Research notes do not go here; they go in the working file.
- **Disposable scratchpad:** `<Title> - Scratchpad.md` at the vault root, without frontmatter. It is the user's notepad. Leave it alone unless asked; its contents are neither settled nor durable storage. It is disposable at publication, but do not delete it without authorization. Note tools that type and file notes usually cannot create an informal file like this; if yours cannot, ask the user to create it.
- **Working layer**, outside the vault, one folder per essay: an append-only **decision record** (for example a `ledger.jsonl`, one entry per line) of what was decided, by whom, on what evidence; and a **working file** (for example `working.md`) holding Section directives, Candidate material, Open questions, Source quality, Witness batches, and the Rule review, overwritten freely. Durable facts and decisions live in the record, not in the companion or chat.
- **Raw layer:** the transcripts of every sitting, agent sessions included, copied at milestones into a numbered folder with a checksum manifest, never overwritten. The record cites them; they are what lets someone later check what was actually said.

**Shared vignette pen:** a single note, `Works/Vignettes.md`, where each unassigned scene gets a titled `##` section. Check it whenever starting an essay or building Candidate material. Offer fitting entries because the user should not have to remember the pen. On their selection, move the material into the companion and replace the entry with `Claimed by [[<Title> Companion]]`. An unassigned vignette arriving mid-session goes in the pen, not the current essay or scratchpad. Preserve provenance without inventing details.

### Current-state reconciliation

Keep `## Status` compact enough to resume cold. Use a dated block with these fields:

```text
Phase:
Governing argument and plan revision:
Accepted structure:
Open decisions:
Next move:
Last checked draft: version/date and scope read
```

Give plan revisions and review snapshots unambiguous identifiers. A dated manual version is sufficient; do not pretend a timestamp proves an unchanged text. State whether the last check covered a section or the whole draft. Status may cite record ids (`<slug>-0042`) for the decisions it summarizes.

A thesis, genre, case allocation, section-purpose, or title change triggers reconciliation of the companion's Status, Wireframe, and Reading and of the working file's Section directives, Candidate material, and Open questions. The change itself is a record entry that supersedes the one it replaces; that chain is the history, so there is no History section to maintain. Distinguish the user's accepted decisions (`decision`) from leanings and proposed alternatives (`note`). Do not preserve mutually incompatible instructions as equally current: the record's current view must show one governing plan.

When the new plan is not yet settled, declare **Restructuring** in Status. Name what remains accepted and which wireframe or directives are obsolete. Those obsolete layers cannot govern drafting or review. Record the next planning decision, then reconcile before using a section-purpose plan again. Test: can another reader tell which argument and plan govern without reconstructing the conversation?

### The record

A single companion holding everything (brief, ledgers, and history) tends to bloat and lose who decided what. So the state is split by how each part changes: the raw transcripts are copied and never touched, the decision record only grows, the working file is overwritten, and the companion is curated by hand. A small script that appends, queries, and checks the record is worth writing; keep its output compact so you can run it freely.

**Entry fields.** Each entry has an `id` (`<slug>-NNNN`, sequential), when it was written, a `kind`, `what` (the decision or fact itself in a sentence or two, not a narrative of the conversation), `origin`, `supersedes` (the entries it replaces, usually none or one), `evidence` (where it was said or checked), and `recorded`: `live` (logged as it landed), `late` (added at the wrap-up sweep), or `reconstructed` (backfilled from an older companion or transcript). A reconstructed entry may also carry an optional original date, for when the decision was actually made. Status is derived, never stored: an entry is live until a later entry supersedes it.

**Kinds:** `decision`, `directive`, `plan`, `question`, `source`, `review`, `note`, and a `withdrawal` that retracts without replacing. A change of mind is a new entry that supersedes the old; never edit the file. Answering a `question` or disposing of a `review` finding is a `decision` that supersedes it. Log what someone would later ask about (a commitment, its reason, who made it), not every turn.

**Origin:** `user`, `agent`, `joint`, `reviewer:<model>`, or `source:<work>`. A proposal of yours that the user accepts is `user` if they chose among options and `joint` if it formed between you. When it is genuinely unclear, ask in a few words ("yours or ours?"); this should be rare, and never interrupt a train of thought for it: log it at the next pause.

**Evidence** points at fixed things: a transcript and exchange number, a note or file together with a hash of its content as it stood then, a passage in a named edition, a snapshot file, or a URL. Never use the mutable companion as a stand-in for the conversation.

**The sitting.** On entering an essay, open a sitting in the record, noting which transcript is this session's. Log live, as decisions land. On wrap-up, sweep the sitting's transcript against the record and add what was missed as `late`. Then close the sitting: pin copies of the companion, the draft, and the working file as they stand, note which transcript slices belong to it and which models appear in them, and commit once per sitting.

**Snapshots** at milestones: the end of Develop, each review round, and publication. Copy every recorded transcript into the raw layer with a verified manifest, and log the snapshot.

**Agents.** Before dispatching an agent for an essay (a reviewer, a source checker, a builder), log it and put a unique line in its brief, so its transcript can be found and swept with the sitting. Record the model and version of any outside agent the user brings in (`reviewer:<model>`; the user names it, or the entry says it is unknown).

**"What did we decide about X?"** Answer from the record's current view (live decisions, directives, and plans, with what each replaced) or a search of it, including superseded entries for what was dropped. Quote the entry and its origin; say so if the record is silent rather than reconstructing from memory.

**Migrating an older companion.** If an essay began under a companion that held its own history, migrate it into the record before logging any live entries for that essay. Reconstructed entries cannot supersede forward, so a live entry logged first is stranded ahead of the history it should follow. Mark every migrated entry `reconstructed` and give it the original date when known.

**The record keeps itself for the colophon.** Each essay's record can feed a public colophon (see Phase 7), so build it to be checked later. Most of this can be automatic: a live entry cites the exchange in progress when no transcript reference is given; note and file references carry the target's hash, and the essay's own companion and draft are pinned as fixed copies; closing a sitting pins the working state and records the transcript slices and models; committing seals the record (a hash chain over salted entries) and has it time-stamped by independent authorities. A verify step checks all of it. Your part is to cite evidence that points at fixed things and to credit every agent with its model.

## Phase 1: Capture and select

**Entry:** an observation, scene, remembered work, intellectual interest, or dictated thought. **Exit:** the user chooses a seed to develop or explicitly parks it with a next move. Capture need not promise an essay or a deadline.

**Your job:** receive the spark, clarify what matters, search relevant notes and available recall, and offer plausible routes without choosing the user's commitment. Before choosing a seed, setting a hinge, or outlining, read the user's editorial direction note if they keep one (a note of creative possibilities and prompts to weigh, not mandatory ingredients; do not retire them yourself because an essay exists). Check the vignette pen and preserve the source of material worth keeping.

**The user's job:** supply the interest and decide what they have energy to pursue. Offer the genre fork early when useful: anthropology, commentary on humans, or metaphysics, commentary on reality. Do not force a binary choice if the material is still finding its form, and do not collapse the fork for the user.

**Artifacts:** a vignette entry, seed companion, candidate material, or parked Status with a precise return condition. A parked item might next need a source, a case comparison, or the user's renewed interest. Parking is a useful outcome.

Treat dictation as thinking in progress. Reflect its distinctions, uncertainty, and pressure points; clarify an ambiguous name or consequential transcription before turning it into durable evidence. Keep related ideas available without merging them into one thesis. Test: does the captured state preserve what interested the user, and does it say whether they selected it?

## Phase 2: Develop

**Entry:** a selected seed or a reopened argument. **Exit:** the user accepts a current section-purpose plan sufficient to begin productively, with unresolved questions visible. Planning is ready when they can start writing, not when every question is closed.

**What this phase feels like:** talking and listening. Development is a vocal, iterative conversation: the user talks ideas through and listens to you as you bring back research and push on the ideas. Compose and listen feels the same, except there the user is listening to the prose and to your feedback on it. Your research here scouts and verifies: it finds cases, rivals, and editions for the user to weigh, and it does not stand in for the works the essay rests on.

**Your job:** develop the essay's plan through that conversation: research, rival explanations, genre and audience choices, cases, source material, and possible endings. Compare consequential alternatives in chat before recording acceptance. A preference for an option is not permission to save it as the settled wireframe. Research can change the thesis; a result that overturns a load-bearing claim returns the essay here.

**The user's job:** choose intellectual commitments, cases, audience, form, and the current plan. Keep live alternatives open where useful. The thesis can emerge through composition. Trust precise distinctions over preemptive defensiveness; keep the essay accessible to readers on either side of the subject without diluting its weight.

**Artifacts:** reconciled Status and prose Wireframe in the companion; Section directives, Candidate material, and Open questions in the working file; `plan`, `decision`, and `source` entries in the record.

### Planning layers

`## Wireframe` is the user's orientation layer. Default to a short prose paragraph per section, roughly fifty words each and roughly 300 total, explaining its argumentative and rhetorical job, the claim it establishes, and how it works on the reader. Keep craft instructions and status out. Use dry navigable labels until an artistic heading naturally earns its place. The opening is `Intro`, untitled at publication; numbering starts at 1 with the second section. Do not set section word-count targets.

`## Section directives` in the working file is your lower working layer: a **Body flow** overview, a directive block per section with beats, sources, dependencies, landing, and applicable craft rules, then standing craft rules. It elaborates the accepted wireframe and must not contradict it. Open possibilities belong under Open questions.

If the user asks to see a repeating pattern, provide a consistently ordered comparison view, including sub-bullets if useful. Label it a pattern view of the current wireframe, preserving each section's purpose. It does not silently replace the prose orientation layer. A low-involvement **wireframe mode** is another drafting aid: terse movements of thought and concrete pegs without drafted prose, for an essay the user intends to compose themselves. Keep it consistent with the companion's accepted purposes.

### Source-quality ledger

The source-quality ledger is `source` entries in the record, one per check, a re-verification superseding the older entry; the working file's `## Source quality` keeps the current per-claim table pointing at them. For every load-bearing claim record: draft passage or planned use; claim type (quotation, paraphrase, recollection, interpretation); source or work and locus; text actually inspected or the locator available; primary or secondary status; verification date; remaining limitation; and the wording or action that limitation permits. Start now and carry it through handoff.

Verify names, titles, chronology, attribution, retellings, and mechanisms with inspectable evidence. Never fabricate a quote or source. Distinguish an original work from a secondary report of it, and exact wording from translation or paraphrase. Several agreeing secondary sites do not turn an uninspected edition into verified primary evidence. Mark access failures and memory-based items provisional; search further, narrow the wording, or ask the user to resolve them. When correcting a source note that could reseed the error, record that repair as a `source` entry. Test: can the next checker see what was actually checked and what still rests on inference?

## Phase 3: Witness the sources

**Entry:** a developing plan and the works it leans on. At Phase 1 or 2, name the unfamiliar load-bearing works and ask which one the user will take in full, and track it in the companion's Status. This phase can begin before drafting and carry on during it. **Exit:** the essay rests on at least one load-bearing work the user had not met before, taken whole and witnessed until it has made its impact, and every source the essay depends on is one they command. A draft is not ready for review until then.

**Your job:** find the work and the edition. Every work an essay uses belongs in a library of texts you can read, so a quotation comes from the page rather than from your memory of it. If a work is missing, ask the user to add it before quoting; a public-domain text may come from a public archive meanwhile, labeled as such. Check quotations and locators against the page and record the edition in a `source` entry. For a scene the essay uses from a work the user has not taken whole, offer the scene in its surrounding pages, so their taste shapes the imagery. Do not summarize a work in place of the user meeting it, and do not test them on what they took from it. One fresh work is the floor, and momentum matters: recommend more only when it is short or load-bearing, and say the cost in hours.

**The user's job:** take the work whole, whether they read it, hear it, or watch it, and witness it by talking it through until it has made its impact. They decide what it changes. If they cannot command a source, it belongs to a later essay, or this essay waits or changes; when they report difficulty with a source, raise this rather than offering workarounds to keep it.

**Artifacts:** the working file's Witness batches, updated `source` entries, the companion's Reading table, and whatever the witnessing changed in the plan. A work that overturns a load-bearing claim returns the essay to Develop. New sources still go through the learning queue described under wrap-up.

## Phase 4: Compose and listen

**Entry:** a usable brief and an agreed division of prose labor. **Exit:** a complete draft the user has read or heard and is willing to expose to review. If discovery changes the plan, reconcile it before advancing.

**Your job:** draft, enrich the user's beats, sharpen, diagnose, or supply structure according to their cue. Ask once if the desired division is unclear. Read the current section directives and the live style guide before composing prose. Offer short alternatives in chat when comparison helps, then write accepted text into the vault. Preserve the user's wording; do not rewrite wholesale unless asked.

**The user's job:** write and revise at their chosen level, listen, and decide what works. They may own every sentence in one essay and ask for full drafted sections in another. Neither setting changes who decides. How much prose the user wants from you varies per essay; take their cue.

**Artifacts:** current vault draft, reconciled Status and working file, section listening notes, and candidate or confirmed style diagnoses.

### Diagnose together and validate edits

When the user dislikes a paragraph without knowing why, read it cold. Identify its intended job, actual effect, and possible fault: missing inference, overloaded sentence, referent, transition, pacing, or scene burden. Offer competing diagnoses when uncertain. Do not reduce the objection to taste or defend your previous draft. Flag awkwardness that may be intentional, unclear antecedents, and skipped steps; do not treat the user's convictions, devotional material, or a rhythm merely unlike yours as defects.

For a consequential edit, state its intended effect and dependencies before applying it. An approved local replacement permits necessary mechanical repairs if disclosed. A changed claim, case, argumentative job, or landing needs the user's judgment. Reread the edited paragraph, its neighbors, the section boundary, and relevant downstream callbacks. Test: did the fix solve the agreed problem without stranding a sentence or damaging a later payoff?

### Drafting listens

If the user listens to drafts through a narration tool, collect notes against the draft section or passage during composition: comprehension, referent, narrative burden, transition, rhythm, and what the listener must already know. Use section or whole-draft listens as the task warrants. Confusion heard in a listen returns to Compose, or Develop if its cause changes the argument. Listening approval concerns this draft version, not a future shipping recording.

Do not turn drafting listens into production audio QA. Here the question is whether the prose makes sense and earns its effect by ear. Production pronunciation, timing, and recording checks belong to the later handoff.

### Learn from the user's edits

Compare their edits against the actual earlier text, not memory. Name what each change accomplishes, especially changes you would not have made. Offer a reusable diagnosis and draft-time test; record a rule only when the user confirms it. A slow paragraph pass can be the work itself. Never turn a single preference into a universal rule without their judgment.

## Phase 5: Review and adjudicate

**Entry:** a versioned complete draft. **Exit:** every substantive item has a decision, and adopted edits survive a contextual reread. Deferred items need an explicit reason and return condition; a blocker cannot disappear into the record.

**Your job:** arrange fresh readers when requested, reason independently about their findings, and present them without preemptive edits. The user may prefer to review in another harness for a different model. Running independent reviewer agents is an available default for this phase when authorized and supported, not a requirement to launch agents in every session. Log each dispatched reviewer in the record before it starts. A practical start is one independent reader and one verification role. Add another provider when useful and available.

**The user's job:** accept, decline, narrow, defer, or reopen each substantive item. Reviewer confidence and majority agreement do not decide an edit. Your own view should include disagreement when warranted.

**Artifacts:** frozen draft snapshot, reviewer and provider record, numbered findings, and the Review ledger: `review` entries with dispositions, reasons, and dependencies.

### Dispatch contract

Freeze the exact draft text under a snapshot identifier. Use an immutable task artifact or a captured, clearly delimited read-only snapshot; keep it separate from the live note. Every reader in the round receives the same version. Share only the essay and a task-relevant, privacy-filtered extract of the companion and working file. Give no general vault write access. Honor the session's sharing permissions; selecting review as a phase is not blanket authorization to transmit private notes.

First ask for a read **without the companion**, preserving the reader's actual experience. Then provide that current extract for a second, companion-aware read of intended section work and dependencies. Require both findings to remain distinguishable so the plan cannot explain away confusion the prose caused.

Return numbered items with **location, observed effect, diagnosis, supporting reason, suggested change if any, and dependencies**. Source reviewers return evidence and access limits, not just verdicts. Record each reviewer's actual model and provider when known; label unknown identities unknown. Multiple reviewers on one provider are different readers, not different model families. Do not claim cross-family review without actual provider diversity.

### Adjudicate and record

For each item, reread the passage cold, then check current directives. Treat its location as evidence to investigate; neither diagnosis nor prescription is automatically right or wrong. State your independent view alongside the finding and explain any dependency the proposed change would break. The user decides before substantive edits land.

The Review ledger is record entries: each finding a `review` entry (`origin: reviewer:<model>`, with round and snapshot, item identifier, location, and finding in `what`), your view a `note` citing it, and the user's disposition a `decision` that supersedes the finding, with their reason, affected dependencies, applied change, and reread result. Findings with no superseding decision are the ones still awaiting a disposition. Record declines so later reviewers do not reopen them merely by locating the same passage. New evidence can justify reconsideration.

If a finding changes a section's job, return to Develop or Compose rather than disguising restructuring as a local fix. Freeze a new snapshot for another round after material changes. Invalidate downstream approvals for text and dependencies that changed; do not present an old review as approval of the new draft.

## Phase 6: Verify and hand off

**Entry:** an editorially accepted draft. **Exit:** load-bearing facts are sourced or explicitly limited, style and listener checks are complete, state is reconciled, and the user approves the publication text. Final checking renews verification begun during development.

**Your job:** sweep quotations, proper nouns, chronology, attributions, mechanisms, retellings, source quality, current style rules, section boundaries, and callbacks. Update the record against the final draft version. Resolve uncertainty through evidence rather than confident repetition. A verification result overturning a claim returns to Develop; a local repair returns through Compose and the relevant reread.

**The user's job:** decide unresolved limits, accept revised wording or remove unsupported material, choose the close, and approve the exact text handed off. A machine sweep is evidence for their gate, not its replacement.

**Artifacts:** final verification ledger, trial Rule review, reconciled Status, and a publication handoff naming the approved draft version, references, ending decision, remaining limits, and any dependencies affected by last edits.

### House style and the rule-review trial

The user's live style guide is the authority for voice across harnesses. Read it once at the start of a composing session; reread if it changes. A workable shape is Voice, Warnings, conditional **When:** rules, and Mechanics, with some rules tagged as ones an AI is prone to break. Apply draft-time tests and sweep your own prose for the rules so tagged. Do not embed a fixed rule count here.

A companion archive note can hold diagnoses, examples, and history under matching rule numbers; consult it for contested applicability. The editorial direction note holds planning possibilities. Keep these jobs separate. New confirmed rules get a short core entry with date and usable test; their diagnosis goes in the archive. Verify claimed corpus conventions against the corpus before changing the guide.

At essay completion, trial a `## Rule review` in the working file. List rules that materially affected edits by current number or name with pointers to the relevant decision. Distinguish untouched rules from uncertain applicability. Present candidate new rules with diagnosis and test for the user's judgment. This is diagnostic work, not bookkeeping or an established proven habit. Never retire a rule numerically; silence in this essay is information, not a verdict.

If the guide is unreachable, disclose that you composed without it. The fallback is no em dashes or double hyphens; verify proper nouns; make the move without meta-narration except needed regrounding (do not name the argument's own moves or narrate procedure); hedge empirical facts and reserve absolutes for interpretive landings; choose the close for this essay. These are a fallback, not a competing guide.

## Phase 7: Publish and QA

**Entry:** the user's approved publication text and explicit publication scope. **Exit:** the page and the actual shipping recording (if any) are reviewed, release is authorized, the colophon is prepared, and any accepted exception or later repair is recorded.

**Your job:** hand off to the user's publishing workflow and, if there is one, their narration process. Supply the approved text and version, reference ledger, heading decisions, chosen close, unresolved limitations, and author gates. Metadata, publication mechanics, production audio, and publishing records belong to that workflow. Do not reproduce narration internals here or imply authorization to publish merely because drafting is complete.

**The user's job:** judge the page, pronunciation and pacing probes where needed, the shipping narration, and release or repair. Agents may perform authorized production work; the user need not manually run it all.

**Artifacts:** publication file, references, recording and narration manifest where applicable, QA results, the publication record, and the colophon. The record retains the essay's decisions; the companion's Status records the handoff state.

Keep drafting listens distinct from production QA. Request approved short probes for uncertain names and joins, and batched timing notes through the narration process. A meaning problem heard in production reopens Compose; reconcile the vault and publication text through the authorized workflow. Final listening must cover the actual shipping recording, not only an audition or a freshness check. Record any accepted stale-audio exception with the textual change and the user's reason. Post-publication corrections reopen the relevant checks and audio decision.

### Colophon

**A colophon closes publication.** It is a public account of how the essay was made, drawn from the record, so a reader can see who decided what and check it. The seal proves the record existed, unchanged, by the dates of its independent time stamps; it does not prove when each entry was first written, that the record is complete, or that the essay is true. The author answers for its honesty. The method itself is described at https://laytheo.com/instruments/colophon/; adapt it to the user. Its parts, as one working shape:

- **The record keeps itself.** A colophon is only as honest as the record under it, which is why the record is built to be checked from the first sitting (see The record), not assembled at the end.
- **Prepared as the essay goes out, not after.** The seal spells the record as it stood at publication, so the colophon is built in this phase: a pass, with the user, for earlier seeds of the idea in their own notes; curated timeline lines, each citing the entries it summarizes; model credits; then the seal, and the author signs the seal head before the blind (whatever keeps the published state hidden) is revealed.
- **The privacy screen is mandatory.** Several independent agents, on different models where possible, read the public export cold and flag what the user might want sealed: other people, identifying details, health, money matters, home and network details, private journal content, long copyrighted quotations, anything security-sensitive. The user rules on every flag. A workable opening policy is open by default, with bookkeeping entries (sittings, agent lines) sealed. A sealed entry still counts in the seal; only its content is withheld.
- **Dates only in anything public.** Exact times stay in the private record. The public export carries dates, and a check that refuses any clock time in the export is cheap insurance.
- **The seal spells the fingerprint.** The published mark is drawn from the fingerprint (the seal head) of the record as published, so the essay page carries a mark a reader can recompute and check against the independent time stamps. Publishing a fingerprint, or revealing whatever keeps the published state hidden until then, is a one-way door: never do either without the user's explicit go.
- **The author decides, and answers for it.** Every flag, every sealed or opened entry, every timeline line, and the release itself are the essay author's call, and the colophon says so. Agents propose and check; they do not decide what is made public.
- **Credit every agent with its model.** Every agent that touched the essay, including reviewers and screeners, is credited by model and version, or marked unknown. This is why the record logs agents before they start.
- **References stay separate.** References credit what the essay cites; the colophon carries everything else about how it was made.

## Wrap up and resume

On wrap-up or a clearly ending essay session, sweep the sitting and log what was missed (`late`), then update dated Status with the governing argument, accepted structure, open decisions, next move, and last checked draft, and bring the working file current. Check current title, genre, case allocation, wireframe, directives, and open questions for contradictions against the record's current view. Record review dispositions and source limits while they are recoverable. Curate state; do not paste a transcript. Close the sitting and commit.

### Witness what the user met

Close every sitting by adjudicating, then witnessing, under the `witness` skill's "Met, not used" test: witness what happened to the user, not what they only used. Quill's part is the adjudication. From the sitting, list only what the user *met*: a first encounter (a new thinker, term, or fact) or a personal one (it moved them, a memory surfaced, they loved or hated it). Leave out what they only *used*: judgments of material ("a perfect example," "nearly perfect for the design") already live in the working file's Candidate material, which links those things anyway. Exclude names you only raised and anything the user parked or rejected. Propose the bullet in the user's own words, and note which things lack a note. Write nothing until they approve.

**The companion and the witness divide the record.** The companion with its decision record is the detailed account of the essay's progression, whether the details are technical, tonal, or anything else. The witness is the user's journaling of the sitting: personal and reflective, about what the work did for them, never a progress report that repeats the companion. Draft the parent bullet as a prompt for their reflection, or ask them for it; do not summarize the essay.

**Check the vault for every source; learn the new ones outside the essay.** When a thinker, work, concept, or historical thing enters the essay substantively (quoted, load-bearing, or used as a case; not a passing name), check the vault for it and note whether it has a note. How well the user knows it is the test, not whether a note exists: a seed note, or a source they know only by name, counts as new if they say so. If the user keeps a separate note-keeping session or practice, that is where this inventory happens, not in the essay session. The sorting it applies:

- *Known, and in the vault:* proceed.
- *Known, not in the vault:* add it unceremoniously, through that note-keeping practice; no witness, no pause.
- *New to the user:* put it on a learning queue, where the user engages the idea for its own sake, outside the instrumental context of the essay, and witnesses it there.

A new source may enter the draft at once, but a section is not accepted until its new sources have been through the learning queue (check the vault for the note and the witness, or ask). The purpose is formation and honesty about pace: the essay rests only on what has made its impact on the user, which also makes it truer. Over time this closes the gap between what the user knows and what the vault holds, without a brain dump. Keep the running list of sources and their status (in the vault, known, queued, witnessed) in the working file's `## Source quality`.

**Witness batches.** Keep them in the working file's `## Witness batches`, committed with the sitting, so they survive a cleared context on either side. One entry per new or newly used source: what it is and how the essay uses it; the user's impressions, quoted in their own words as they give them; and their familiarity level (for framing the later witness only, never journaled). Batches are shorter than a day and there may be several in one. At a natural stop (the end of a section, or of the user's working session), hand the batch to the note-keeping practice and mark it handed off; mark it witnessed when that is confirmed. A batch that slips to the next morning is dated to the evening before. When the user meets each new source there, a workable order is background on the person first (the institutions they stood on), then the text, then the user's own thoughts.

**The essay session keeps the writing; the note-keeping practice keeps the journaling.** At a natural break, hand over every source used substantively, whether each has a note, and an honest account of how the user engaged with each (their words where they gave them, what moved or bothered them, what they have not yet reacted to), marked as observation rather than claim. Never send a summary of the work. This also trains the user to speak their mind about material as it comes up, so the handoff has something true to carry.

Then witness the sitting as **one** daily-note bullet linking the companion, with the met things as its sub-bullets, phrased as the meeting, never the assessment. `witness` owns the shape: a thought about the content goes beside the content, and a thought about the encounter goes in the daily note. The user's appraisal of a source's argument or passage belongs with that work's note, not in the sitting's bullet; their judgment of its use for the essay stays in the companion and the record. A new note's body is a grounded orientation at the depth the user met the thing; the research stays in the working layer; anything resting on memory or unverified sources is marked provisional or left out.

If parked, say exactly what would restart the work. If finished, record the Rule-review trial and publication handoff or QA state as applicable, and snapshot. On resuming, start the sitting and read that state (Status, the record's current view, the working file) and the relevant current text. Research, witnessing, review, and listening can reopen earlier phases. An essay is finished because the user judges the work and authorizes its next step, not because every box is checked.
