---
type: prd
status: draft
date: "{{YYYY-MM-DD of the last change to this document}}"
owner: "{{who decides the goals}}"
---

<!-- status: draft, then agreed once the owner accepted the goals and requirements, then shipped. Or dropped. -->

# {{Product or initiative name}}

## Problem

{{Who has the problem, what they do today instead, and what that costs them. Give the evidence: the owner's own words with their date, an issue, a measurement.}}

## Goals

<!-- Goals come from the owner. Write down what they said, with the date. When a goal is missing, ask for it under "Risks and open questions"; do not invent one. -->

- **G1** {{Outcome the owner wants}}, reached when {{a signal you can observe or measure}}. Source: {{who said it, and when}}.
- **G2** {{The next goal, in the same form.}}

## Non-goals

- {{What this deliberately leaves out, and why. A reader should not have to guess whether it was forgotten.}}

## Users

- {{A kind of user, what they reach the product through (a browser, a terminal, a CLI, an MCP server, an API), and what they come to do. Agents count as users.}}

## Requirements

| ID  | The product must                        | Serves | Spec                                                            |
| --- | --------------------------------------- | ------ | --------------------------------------------------------------- |
| R1  | {{One observable capability, one line}} | G1     | {{Path to its feature spec, or "none" when one line is enough}} |
| R2  | {{The next capability}}                 | {{G…}} | {{Path or "none"}}                                              |

<!-- Every requirement serves at least one goal and every goal has at least one requirement. An ID stays with its requirement; the ID of a removed one is not given out again. -->

## Constraints

- {{A limit the solution must respect: platform, licence, cost, privacy, or a step that stays with the human. Give its source.}}

## Order of work

1. {{The first slice that is useful on its own: which requirements it covers, and what the owner can try afterwards.}}
2. {{The next slice.}}

## Risks and open questions

<!-- Delete this section when there is neither. -->

- {{A risk: what could make this fail, and what would show it early.}}
- **Q1** {{A question whose answer changes a goal or a requirement, the person who can answer it, and the options you see.}}
