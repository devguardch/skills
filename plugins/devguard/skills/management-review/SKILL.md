---
name: management-review
description: Prepare an ISO/IEC 27001:2022 management review (clause 9.3) from the ISMS an organization runs in devguard. Gathers the inputs 9.3.2 a to g for the period, drafts each one with its sources, proposes them to devguard so they print in the inputs report, writes the agenda, and turns the meeting notes into draft minutes and an action list. The agent prepares; top management reviews, decides and concludes. Use when someone asks to prepare, hold or write up a management review in devguard.
license: MIT
---

# Management review

Under ISO/IEC 27001 clause 9.3, top management reviews the ISMS at planned intervals, decides what to improve and what to change, and concludes whether the ISMS is still suitable, adequate and effective. The decisions and the conclusion are theirs. This skill prepares everything around the meeting from the data the organization already keeps in devguard.

In devguard, a management review is a run of a checklist process made from the built-in `management-review` template: inputs, decisions, conclusion, then the minutes filed as a record and every action entered as a task. People tick that checklist; an agent cannot start or finish a run.

## Rules

These hold for the whole session, whatever the user asks.

1. **Prepare, never conclude.** Never write the conclusion on suitability, adequacy and effectiveness, never decide an improvement or a change, and never finalize the minutes. Write what management said, not what it should say. devguard refuses a review's conclusions, its action tasks and a final record from an agent; do not look for another way in.
2. **Write only what this skill needs.** The only writes are:
   - `proposal.create` with kind `MANAGEMENT_REVIEW_INPUT`;
   - a draft record for the minutes, in the category the organization files them in;
   - a process from the `management-review` template, if the organization has none.

   Nothing else, even when a fix elsewhere is one call. Report it instead.
3. **Ask before every write.** Show what you are about to write, as a table or the full text, and wait for an explicit yes in this conversation. A yes covers that batch only.
4. **Every input has a source.** Each statement names the devguard records it rests on, by the ID the app displays. Open each proposal's `summary` with "Drafted by an AI agent from" and the period it covers.
5. **Bring the bad news plainly.** Missed objectives, overdue actions, risks waiting for acceptance and repeated findings go at the top, not at the end. A review that only reports good news is the first thing a certification auditor questions.
6. **Do not copy the standards.** ISO text is copyrighted. Describe a requirement in your own words and cite its clause.
7. **Language.** Talk in the user's language. Write anything that goes into devguard in the language of the organization's records.

## Access

Connect the devguard MCP server at `https://app.devguard.ch/api/mcp/` and sign in with "Allow read and write". Writes over MCP need a paid devguard plan. With read-only access, the inputs and the drafts still work, but the proposals and the minutes have to be entered by hand. If the devguard tools are missing, ask the user to connect devguard as described in https://docs.devguard.ch/settings/integrations/mcp (with the devguard plugin in Claude Code, `/mcp` signs in).

- The server lists ready-made read tools for common questions. This skill uses `listPeople` (who holds which role), `listProcesses` and `listProcessRuns` (the review process and its past runs), `listDeadlines` (what is overdue) and `getRiskCriteria` (which risk levels are acceptable). `searchApi` does not find these, because they are not API operations.
- For everything else, `searchApi` finds operations by keyword and returns each one's name and input schema. Search before each new kind of call. Never guess an operation name or a field.
- `readApi` runs a read and `writeApi` a write. The connection fills in the organization.
- Lists come in pages. Ask for `limit: 100` and read every page before you count or conclude anything.
- The API returns bare numbers. Write an ID the way the app shows it, so a search in the app finds it: the prefix, then the number padded to three digits.

  | Entity | ID | Entity | ID |
  | --- | --- | --- | --- |
  | Task | TSK-087 | Risk | R-017 |
  | Treatment action | RTA-019 | Risk review | RAR-002 |
  | Evidence | EV-008 | Access review | EAR-004 |
  | Record | RE-003 | Asset | A-022 |
  | Incident | INC-001 | Asset review | AAR-001 |
  | Supplier | V-014 | Supplier assessment | VA-001 |
  | Supplier review | VAR-001 | Integration check | CHK-001 |

## Steps

### 1. Set up

Find out, from devguard first and then from the user:

- the process made from the `management-review` template, and when its last run was. If there is none, offer to create it with `process.create` and `templateKey: management-review`;
- the review period: from the last review to the meeting date;
- who attends: top management, and the owners who report on their areas;
- the record category the minutes go in, and its template's headings.

### 2. Gather the inputs

Call `managementReview.inputs` with `from` and `to` for the period. Send `to` as the end of the day (`2026-12-31T23:59:59Z`), because a bare date drops the last day. It returns:

- the open actions from earlier reviews;
- audits and their findings;
- findings by source, type and status;
- process runs, including feedback and change requests;
- KPIs against their targets;
- incidents, suppliers and their reviews;
- risks and risk reviews by level and treatment;
- inputs already prepared and accepted for the period.

The report leaves out four inputs, so collect them yourself:

- **b, external and internal issues:** read the organization's scope and context documents, and ask what changed: market, law, technology, organization. Ask whether climate change is still judged relevant (4.1, as amended in 2024).
- **c, interested parties:** read who they are and what they require, and ask what changed in their needs and expectations.
- **d, objectives:** find the information security objectives and measure each one against its target.
- **g, opportunities for improvement:** collect the opportunity-for-improvement findings, repeated nonconformities and ideas from the owners.

### 3. Draft the inputs

Write one input for each item of 9.3.2:

| Input | Covers |
| --- | --- |
| a | status of actions from earlier reviews |
| b | changes in external and internal issues |
| c | changes in the needs and expectations of interested parties |
| d | performance: nonconformities and corrective actions, monitoring and measurement results, audit results, objectives met |
| e | feedback from interested parties |
| f | results of the risk assessment and status of the treatment plan |
| g | opportunities for continual improvement |

Each input states the facts with IDs, the trend since the last review, and what management has to decide, such as a risk above the acceptance threshold, a missed objective or a resource request.

Show the drafts. On a yes, call `proposal.create` once per input, with kind `MANAGEMENT_REVIEW_INPUT`, a `title` such as "9.3.2 b External and internal issues", the `summary`, and `periodFrom` and `periodTo` as full datetimes. Give the user each proposal's `decideAt` link. Once accepted, the inputs print in the "Prepared inputs" section of the inputs report (Reports, Management Review), marked as drafted by an AI agent and accepted by the person named.

### 4. Agenda

Write the agenda from the checklist: the open actions, inputs a to g, the decisions (continual improvement, changes to the ISMS, resources), the conclusion, and who files the minutes and enters the actions. Put the items that need a decision first.

### 5. After the meeting

From the user's notes, draft the minutes:

- date, attendees and the period reviewed;
- the inputs reviewed;
- the decisions on continual improvement and on changes to the ISMS, including resources;
- the conclusion on suitability, adequacy and effectiveness, as management stated it;
- every action with an owner and a due date.

On a yes, create a draft record in the minutes category and keep the template's headings. `record.patch` replaces the whole content, so send the full document each time. Then give the user the actions as a list: devguard lets only a person enter tasks on the review. The user ticks the checklist, enters the conclusion, uploads the inputs report to the run and finalizes the minutes.

## Done when

- every input a to g is drafted with its sources and proposed, each with its decide link;
- the agenda is with the user;
- after the meeting, the minutes exist as a draft record and the user has the action list.
