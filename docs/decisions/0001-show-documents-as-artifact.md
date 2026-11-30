---
type: adr
status: proposed
date: "2026-11-30"
decider: "The repository's owner, called the person below"
---

# Show agent-written documents as a claude.ai artifact, not as a page built by a GitHub workflow

## Context

Agents write feature specs, PRDs and ADRs as Markdown files from the forms in `templates/`, and the person wants to read them in a browser. Two ways to get such a page exist in this repository. All file references below were read at commit `c63015c` on 2026-11-30.

What the person said, relayed by @cloud-fable in a document request on 2026-11-30 and quoted in the original German:

- "ich würd erstmal nur wollen das so ein template mit dem artefact tool aus claude.ai generiert wird das wäre x10 besser als über github workflow tbh". In English: for now, a template of this kind should be produced with the claude.ai artifact tool, which the person rates far above the route through a GitHub workflow. I read "the artifact tool from claude.ai" as the Artifact tool of a Claude Code session, which publishes a page on claude.ai, because the same request asks a local session to do the publishing.
- "das artefact dient nicht für human zum erstellen oder editieren sondern observen". In English: the artifact is there for the person to observe, not to create or edit documents.
- claude.ai normally has no access to the person's computer. Through the relay connector the person and claude.ai can work with the local agents as long as the Mac is awake, without depending on GitHub workflows or other tools. Relayed and not checked from this repository; the connector's own instructions would settle it.
- "ich weiß das githubs workflow die ci arbeit übernimmt aber dadurch haben wir gleichzeitig das speichern von dem artefact falls doch ein connection problem auftritt oder denkst du sollen wir wirklich nur auf claude.ai speichern?" In English: the workflow does the CI work, and the person assumes it also stores the artifact in case the connection fails; they ask whether the documents should really be stored on claude.ai only. This is Q1.

What the repository shows today:

- The only page a workflow builds is the browser app. `.github/workflows/deploy-pages.yml:3-7` runs on every push to `main`, with no path filter, so a commit that changes only a Markdown document starts it too. It runs lint, the format check, the link check, the build and the Playwright suite (lines 35, 38, 44, 48, 63) and uploads `dist` alone (line 76).
- That build does not contain the documents. `grep -rn -E 'templates/|docs/' src` printed nothing on 2026-11-30, and `AGENTS.md:106` says that nothing in `src/` reads the templates. Showing documents on the Pages site would need a new build step.
- The workflow cannot store anything in the repository: its token has `contents: read` (`deploy-pages.yml:9-12`). A document is stored on GitHub by `git push`, whether or not a workflow runs afterwards.
- The last two finished runs took 61 and 81 seconds from creation to completion, and the run before them was cancelled by a newer push (`gh run list --workflow deploy-pages.yml`, 2026-11-30; `cancel-in-progress` at line 16).
- The Pages site is public (`gh api repos/ANcpLua/PRD-Template-Product-Requirements-Document/pages` returned `"public": true` on 2026-11-30), and so is the repository (`"visibility": "public"`, same date).
- The artifact route exists since commit `429d100` (2026-11-30). `templates/viewer.html:594-598` loads a `viewer.json` published next to it, and line 559 loads each Markdown file that list names. `templates/README.md:97-103` records that the three templates, published this way from Claude Code, render as a private artifact on claude.ai, with no build step and no CI run. The Artifact tool listed that page as "Agent Document Templates", updated 2026-11-30, when I read its list on 2026-11-30.
- An artifact is a copy taken at publish time. A push does not change it (`templates/README.md:115-119`).

## Decision

A document that an agent writes is shown to the person as a private claude.ai artifact, which the agent publishes from `templates/viewer.html` together with the Markdown file; no GitHub workflow builds a page for it, and nobody creates or edits a document on that page.

It wins because the person asked for it (2026-11-30, relayed by @cloud-fable) and because the page needs no build: it exists as soon as the agent publishes, it stays private, and a failing lint rule or browser test of the app cannot hold it back. The workflow route has none of the three properties today.

Where the documents are stored is not decided, and this record does not choose it. Q1 asks for it.

## Options considered

### Reading view: a page built by a GitHub workflow

The route the browser app uses. For documents it would need a step that turns Markdown into a page inside `dist`, because the build does not contain them today (see Context). Every change to a document would wait for lint, format check, link check, build and the Playwright suite, 61 to 81 seconds in the two runs measured on 2026-11-30, and `AGENTS.md:64-65` says a failing test blocks the deploy. The page would be public like the rest of the site. Not chosen: the person rated the artifact route far above it (2026-11-30, relayed).

### Reading view: a private artifact that the agent publishes

Chosen. `templates/viewer.html` is published unchanged with a `viewer.json` and the Markdown files; it shows each prompt and guidance comment that is still open and reports a document without either as complete (`templates/viewer.html:525-532`). The page has one control besides the document tabs, a button that copies the Markdown (line 353), so it offers no way to edit. Its limits: it is a copy, so it is out of date after every change until an agent publishes again, and publishing needs a running Claude Code session on the Mac. Unverified: whether a cloud session, which works on a fresh clone, can publish to the same page; trying it once from a cloud session would settle it.

### Storage: the Markdown file in Git is the source, the artifact is a copy

What `templates/README.md:97` and `:115` describe today, and what a Claude Code agent recommended on 2026-11-30 (relayed by @cloud-fable; the person has not answered). The file is stored on GitHub by the push, with its history, and no workflow is involved in that (see Context). This covers the case the person names: when claude.ai or the connection to it fails, the document is still in the local checkout and on GitHub. The references the templates rely on, such as `docs/specs/search.md, A2`, and the completion check `grep -nE` on a file (`templates/README.md:45-50`, `:71-75`) need the file to exist in a repository. Open, see Q1.

### Storage: on claude.ai only

The artifact would be the only copy. Agents on the Mac would read the document back through the Artifact tool, and a document would have no path that a commit or another document can refer to. The published page shows what was uploaded at publish time. Unverified: whether claude.ai keeps earlier versions of an artifact's files and whether they can be exported in bulk; the Artifact tool's documentation or one test publish with two versions would settle it. Open, see Q1.

## Consequences

- A reading view no longer waits for CI and cannot be blocked by the app's lint, build or tests. It is private, while this repository and its Pages site are public.
- The page shows the state of the last publish. An agent publishes again after every change to a shown Markdown file or to `viewer.html`; a push alone leaves the page as it was. Nothing checks this. The instruction is `templates/README.md:115-119`.
- A change needs a live Claude Code session on the Mac. While the Mac is off, the published page can still be read but not updated (the second half relayed from the person, 2026-11-30, not checked here).
- Nobody edits on the page. A wish for a change goes to an agent, which changes the Markdown file and publishes again. The instruction is `templates/README.md:105-106`; the viewer has no editing control.
- As long as documents live in this repository, each one is public on GitHub, and each push of one starts the deploy workflow. The format check there covers every Markdown file (`package.json:23`), so a document that Prettier would reformat fails the deploy of the app.
- One page per repository holds that repository's documents (`templates/README.md:108-113`). The page "Agent Document Templates" keeps showing the blank forms and is not the page for this repository's filled documents.

## Revisit when

The person answers Q1: the storage half of this record is then written down in a new ADR or this one is accepted as it stands. After that, when a reader other than the person needs the documents, since the artifact is private, or when the Artifact tool no longer serves Markdown files published next to `viewer.html`.

## Open questions

- **Q1** Where are the documents stored? The person can answer it. Options: (a) the Markdown file in the Git repository is the source, GitHub holds the pushed copy and the artifact is a copy for reading, which is what `templates/README.md` describes today and what a Claude Code agent recommended on 2026-11-30; (b) the documents are stored on claude.ai only, with no file in a repository. A fact that bears on the choice: the pushed copy on GitHub exists through `git push` alone, so option (a) does not bring back a dependency on GitHub workflows.
