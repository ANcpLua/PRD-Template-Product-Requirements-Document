---
type: spec
status: draft
date: "{{YYYY-MM-DD of the last change to this document}}"
prd: "{{path and requirement this implements, such as docs/prd/search.md#requirements R2; delete the line when there is no PRD}}"
---

<!-- status: draft, then agreed once the human accepted the criteria, then implemented once every proof passes. Or dropped. -->

# {{Feature name, as its user would call it}}

## Goal

{{One sentence: who can do what afterwards that they cannot do today.}}

Requested by {{who asked for it, and when}}.

## Out of scope

- {{Something a reader could expect from this feature and will not get, with the reason or the place that handles it instead.}}

## Today

{{What happens now, and where you saw it and when: `path/file.ext:line`, a command with its output, or a test name. A few sentences or a short list, limited to what the criteria change.}}

## Behaviour

{{What the feature does as seen from outside: the UI, the CLI, the API. For a command or an API, show one call and its exact expected output in a code block.}}

<!-- For a feature that an agent runs or calls (a tool, a CLI, an MCP server), also state which tools and data it may touch, where it stops for the human's approval, and what it does when a call fails. -->

## Acceptance criteria

### A1

When {{starting state}} and {{action}}, then {{result visible in the UI, CLI or API}}.

**Proof:** {{A test name, or a command and the output that shows the result.}}

### A2

When {{edge case or failure}}, then {{observable behaviour}}.

**Proof:** {{How to trigger the case, and what shows the result.}}

<!-- Add A3, A4 and so on. At least one criterion covers a failure or an edge case. An ID stays with its criterion; the ID of a removed criterion is not given out again. -->

## Open questions

<!-- Delete this section when there is no open question. -->

- **Q1** {{A question whose answer changes the implementation or a criterion, the person who can answer it, and the options you see.}}
