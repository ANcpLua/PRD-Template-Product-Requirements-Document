# Templates for documents an agent writes

Three Markdown forms that an agent copies, fills in and commits: a feature spec,
a PRD and an ADR. They are written for Claude Code working for one person. Each
is short, asks for evidence, and separates what the agent can find out from what
only that person can decide.

These files are independent of the browser app in `src/`. The app does not read
them and they are not generated from `src/data/prd.ts`.

## Which one

| Situation                                                               | Use                                                                           |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| The outcome and its check fit in one line each                          | A checklist, such as a Vitals list. No document.                              |
| One feature whose behaviour, examples or edge cases outgrow those lines | [`feature-spec.md`](./feature-spec.md)                                        |
| Several features that serve one product goal                            | [`prd.md`](./prd.md), then a feature spec for each requirement needing detail |
| A choice between real alternatives whose reasons must outlive the task  | [`adr.md`](./adr.md)                                                          |

There is no BRD template. A BRD argues for budget and stakeholder approval, and
neither exists when one person works with agents. The part of it that matters
here, why the work is worth doing, is the Problem section of the PRD.

## Where the filled document lives

In the repository that owns the topic, under the folder it already uses for such
documents. When it has none:

| Type         | Path                            |
| ------------ | ------------------------------- |
| Feature spec | `docs/specs/<slug>.md`          |
| PRD          | `docs/prd/<slug>.md`            |
| ADR          | `docs/decisions/NNNN-<slug>.md` |

`NNNN` is the next free four-digit number in that folder, starting at `0001`.
`<slug>` is the title in lowercase, a few words joined by hyphens.

## Filling one in

1. Copy the template to its place. The template itself stays as it is.
2. Replace every `{{…}}` prompt with content, and delete every `<!-- … -->`
   comment once you have followed it. Where a template shows a second entry of
   the same form (`G2`, `R2`, `A2`, a second option), it shows how further
   entries look; delete the ones you do not need.
3. The document is complete when this prints nothing (`grep` then exits with
   status 1):

   ```sh
   grep -nE '\{\{|<!--' <file>
   ```

   A document that has to quote `{{` or `<!--` itself still produces hits; read
   each one and confirm it is content.

4. Delete a section marked as deletable when it does not apply. Keep every other
   section. When you cannot fill one, write one line that says what is missing
   and names the open question that asks for it.
5. Write the document in the language the repository's other documents use.

## Rules the prompts rely on

- **Evidence.** A statement about how something behaves today carries where you
  saw it and when: a file and line with the commit you read it at, a command and
  its output, a test name, or a page with the date you read it. Mark what you
  could not check as unverified and say what would settle it.
- **What the person decides.** The goals, non-goals and priorities of a product
  come from the person the work is for. Write down what they said, with the
  date. When one is missing, ask one concrete question under the open questions;
  do not fill the gap with a guess. The "Out of scope" list of a feature spec is
  yours to draft: list what follows from the request, and ask about the rest.
- **Stable IDs.** Goals are `G1`, `G2`; requirements `R1`, `R2`; acceptance
  criteria `A1`, `A2`; open questions `Q1`, `Q2`. An ID stays with its item when
  the text changes, and the ID of a removed item is not given out again.
  Checklist items, commits and other documents refer to them, for example
  `docs/specs/search.md, A2`.
- **Proof.** Each acceptance criterion names a test or a command and the output
  that shows it holds. In a draft, a proof may name a test that does not exist
  yet, and says so. A spec is `implemented` only when every proof exists and
  passes.
- **Status.** The `status` line in the front matter moves only for the reason
  given below.

| Type | Status values                                    | Moves forward when                                               |
| ---- | ------------------------------------------------ | ---------------------------------------------------------------- |
| spec | `draft`, `agreed`, `implemented`, `dropped`      | the person accepted the criteria; then every proof passes        |
| prd  | `draft`, `agreed`, `shipped`, `dropped`          | the owner accepted goals and requirements; then the work shipped |
| adr  | `proposed`, `accepted`, `rejected`, `superseded` | the decider decided; later a new ADR replaced it                 |

An accepted ADR is not rewritten. A new ADR replaces it and names it in
`supersedes`. Once the new one is accepted, the old one gets `status: superseded`
and a `superseded_by` line with the new path in its front matter; nothing else
in it changes. A decision that is dropped without a successor also gets a new
ADR, which records the reversal and its reason.

## Showing a document in the browser

The Markdown file stays the source. For a reading view, publish
[`viewer.html`](./viewer.html) with Claude Code's Artifact tool, and publish the
Markdown files and a `viewer.json` that lists them next to it. The page loads
them, shows each `{{…}}` prompt and each guidance comment that is still open, and
reports a document without either as complete. It needs no build step and no CI
run. Measured on 2026-11-30 from Claude Code: the three templates, published this
way, render as a private artifact on claude.ai.

The page is for reading. Nobody writes or edits a document there: an agent
changes the Markdown file and publishes again.

`viewer.json` has one entry per file: `id` (letters, digits and hyphens; it is
the part after `#` in the link), `file` and `label`. To show the documents of a
repository, write a `viewer.json` that lists them into a scratch folder and
publish `viewer.html` with that file and the documents. `viewer.html` carries no
title of its own, so pass the page's name as `title`, such as
`vitals documents`; one page per repository keeps its documents together.

The artifact is a copy taken at publish time. A push to the repository does not
change it, so publish again after every change to a shown Markdown file or to
`viewer.html`. From a new session, first find the existing page with the
Artifact tool's list (the templates page is titled "Agent Document Templates")
and pass its link as `url`; a publish without it creates a second page.

## Changing a template

The text here is original and MIT-licensed, like the rest of the repository.
Templates from other projects are a reference for structure only; their wording
does not go in. Keep URLs out of this folder: `LINKS.md` is generated from
`src/data/prd.ts`, `README.md` and `AGENTS.md`, so a link added here would not be
registered or checked.
