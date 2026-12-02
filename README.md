<p align="center">
  <img src="plugins/devguard/assets/icon.png" width="88" alt="devguard">
</p>

<h1 align="center">devguard skills</h1>

<p align="center">
  Skills that let an AI agent work in the ISMS you run in <a href="https://devguard.ch">devguard</a>, for Claude, ChatGPT and Codex.<br>
  The agent prepares and proposes. A person decides.
</p>

<p align="center">
  <a href="https://github.com/devguardch/skills/actions/workflows/ci.yml"><img src="https://github.com/devguardch/skills/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="plugins/devguard/plugin.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdevguardch%2Fskills%2Fmain%2Fplugins%2Fdevguard%2Fplugin.json&query=%24.version&label=version&color=F55068" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/devguardch/skills?color=blue" alt="MIT license"></a>
  <a href="#claude-code"><img src="https://img.shields.io/badge/Claude_Code-plugin-D97757" alt="Claude Code plugin"></a>
  <a href="#codex-and-the-chatgpt-desktop-app"><img src="https://img.shields.io/badge/ChatGPT_%26_Codex-plugin-10A37F" alt="ChatGPT and Codex plugin"></a>
  <a href="https://docs.devguard.ch/settings/integrations/mcp"><img src="https://img.shields.io/badge/MCP-app.devguard.ch-555" alt="MCP server"></a>
</p>

## Skills

| Skill | What it does | Run it |
| --- | --- | --- |
| [isms-setup](plugins/devguard/skills/isms-setup/SKILL.md) | Builds an ISO/IEC 27001:2022 ISMS that describes what you really do: scope, policies, roles, objectives, registers (clauses 4 to 7, 9.1) | `/devguard:isms-setup`, or ask "help us set up our ISMS" |
| [risk-assessment](plugins/devguard/skills/risk-assessment/SKILL.md) | Assesses and treats risks on your own criteria and prepares the Statement of Applicability (6.1.2, 6.1.3, 8.2, 8.3) | `/devguard:risk-assessment`, or ask "re-assess our risks" |
| [internal-audit](plugins/devguard/skills/internal-audit/SKILL.md) | Prepares an internal audit (9.2) | `/devguard:internal-audit`, or ask "prepare our internal audit" |
| [management-review](plugins/devguard/skills/management-review/SKILL.md) | Prepares the management review (9.3) and drafts its minutes | `/devguard:management-review`, or ask "prepare our management review" |

Every skill works from the data you already keep in devguard and names the records each statement rests on. It never approves, accepts, verifies or concludes anything, writes only what its job needs, and asks before every write. On its side, devguard refuses every decision from an agent, whatever the agent is told.

### isms-setup

The skill interviews you about how the organization works, then drafts the ISMS around that, not around a template:

1. **Adopt the standard.** ISO/IEC 27001:2022, with a roadmap to your target date if you have one.
2. **Foundation.** Scope and context, the information security policy, objectives and the monitoring plan, from devguard's templates rewritten to match practice.
3. **Topic policies.** Only the ones you need, each with an owner, a review schedule and its clauses and controls mapped.
4. **Registers.** Roles with their competence, assets, suppliers, trainings, and a record category for each recurring activity.

Planned measures are written as planned, with a date and an owner. Every policy stays a draft until a person approves it.

### risk-assessment

1. **Criteria.** Reads your risk criteria and rates only on your scales.
2. **Identify.** Finds risks in your assets, suppliers, incidents, findings and failing checks, and what changed since the last review.
3. **Analyse and evaluate.** Proposes ratings before and after treatment, each with its reason. The residual rating counts only controls in place today.
4. **Treat.** Drafts treatment actions with owners and due dates, and links them to their controls.
5. **Statement of Applicability.** Proposes applicability and a justification for each change.
6. **Risk review.** Starts the review that records the assessment, for the risk owners to decide.

Ratings, treatment and applicability go to devguard as proposals. The risk owners accept them, accept the residual risk and approve the SoA.

### internal-audit

An internal audit is done by a person: they interview, look at evidence, take samples and sign the report. This skill does the preparation around them:

1. **Programme and plan.** The scope comes from your SoA and risk register: clauses 4 to 10 every year, every applicable Annex A control once in the three-year cycle, and every year the controls with high risks, open findings or failing checks.
2. **Pre-audit gap check.** Missing or outdated evidence, policies without a control, overdue reviews and tasks, and inactive integration checks.
3. **Consistency check.** Policies, controls, risks and treatment actions that contradict each other.
4. **Checklists.** Interview questions for each area and role, with a sample and how it was picked.
5. **Findings.** Graded as major, minor, observation or opportunity for improvement, and proposed to devguard for a person to accept.
6. **Report.** A draft of the audit report and the input for the management review (9.3).

The skill writes nothing outside the audit and its proposals.

### management-review

1. **Inputs.** Gathers the inputs a to g of clause 9.3.2 for the period, with the bad news first, and proposes each one to devguard. Once accepted, they print in the management review report.
2. **Agenda.** Puts the items that need a decision first.
3. **Minutes.** Turns your notes from the meeting into draft minutes and an action list.

Top management decides and concludes. People tick the review checklist, enter its actions and finalize the minutes.

## Install

### Claude Code

```
/plugin marketplace add devguardch/skills
/plugin install devguard@devguard
```

Then run `/mcp` to sign in to devguard, and run a skill, such as `/devguard:internal-audit`, or just ask "prepare our internal audit".

### Codex and the ChatGPT desktop app

```
codex plugin marketplace add devguardch/skills
codex plugin add devguard@devguard
codex mcp login devguard
```

The ChatGPT desktop app reads the same setup: once the marketplace is added, you can also install devguard from its Plugins Directory.

### Other clients

Connect your client to devguard as described in [Connect your AI](https://docs.devguard.ch/settings/integrations/mcp). Then add the skills you want:

- **claude.ai and Claude Desktop:** upload each skill's zip, such as `internal-audit.zip`, from the [latest release](https://github.com/devguardch/skills/releases/latest).
- **ChatGPT on the web:** add devguard as a custom MCP server under **Plugins**, then upload the skills under **Plugins**, **Skills**. ChatGPT offers skills on its Business, Enterprise, Healthcare and Edu plans.
- **Any client that reads the Agent Skills format:** add the folders under [`plugins/devguard/skills`](plugins/devguard/skills), each a plain `SKILL.md`.

## Requirements

- A devguard organization with ISO/IEC 27001:2022 adopted.
- A connection that may write, which needs a paid devguard plan. See [What your AI can change](https://docs.devguard.ch/settings/integrations/mcp#what-your-ai-can-change). With read-only access, the checks and drafts still work, and you enter the results yourself.
- If you connect with a token, give it **Read** on all areas and **Write** only on the areas the skills you use need. devguard then refuses any other write, whatever the agent is told.

  | Skill | Write on |
  | --- | --- |
  | isms-setup | Policies, Controls & frameworks, Organization structure, Tasks, Records, Assets, Vendors, Trainings |
  | risk-assessment | Risks, Controls & frameworks, Proposals |
  | internal-audit | Audits, Proposals |
  | management-review | Processes, Records, Proposals |

## Your data

The skill runs in your AI client. Your ISMS data goes to the model that client uses, under that provider's terms and in its region. If the data has to stay in the EU or in Switzerland, choose a client and model hosting that keeps it there.

## Repository layout

```
.claude-plugin/marketplace.json        marketplace for Claude Code
.agents/plugins/marketplace.json       marketplace for Codex and ChatGPT
plugins/devguard/
├── .claude-plugin/plugin.json         plugin manifest for Claude
├── plugin.json                        portable manifest for ChatGPT and Codex
├── .mcp.json                          devguard MCP server for Claude
├── mcp.json                           devguard MCP server for ChatGPT and Codex
├── assets/icon.png
└── skills/
    ├── isms-setup/SKILL.md
    ├── risk-assessment/SKILL.md
    ├── internal-audit/SKILL.md
    └── management-review/SKILL.md
```

## Development

CI validates every push and pull request: the plugin and marketplace with `claude plugin validate`, the portable manifests against the [Agent Plugins schemas](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json), and that both manifests carry the same version. Run the Claude check locally with:

```
claude plugin validate .
claude plugin validate plugins/devguard
```

### Releasing

1. Raise `version` in both manifests and commit: `plugins/devguard/.claude-plugin/plugin.json` for Claude, and `plugins/devguard/plugin.json` for ChatGPT and Codex.
2. Run `claude plugin tag plugins/devguard --push`. It validates the plugin, tags the commit `devguard--v<version>` and pushes the tag.
3. The release workflow publishes a GitHub release for the tag, with one zip per skill for the Claude apps.

## License

MIT, see [LICENSE](LICENSE).
