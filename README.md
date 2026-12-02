<p align="center">
  <img src="plugins/devguard/assets/icon.png" width="88" alt="devguard">
</p>

<h1 align="center">devguard skills</h1>

<p align="center">
  ISO/IEC 27001 skills that let an AI agent work in the ISMS you run in <a href="https://devguard.ch">devguard</a>, for Claude, ChatGPT and Codex.<br>
  The agent prepares and proposes. A person decides.
</p>

<p align="center">
  <a href="https://github.com/devguardch/skills/actions/workflows/ci.yml"><img src="https://github.com/devguardch/skills/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="plugins/devguard/plugin.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdevguardch%2Fskills%2Fmain%2Fplugins%2Fdevguard%2Fplugin.json&query=%24.version&label=version&color=F55068" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/devguardch/skills?color=blue" alt="MIT license"></a>
</p>

## Skills

| Skill | What it does |
| --- | --- |
| [isms-setup](plugins/devguard/skills/isms-setup/SKILL.md) | Builds an ISMS that describes what you really do: scope, policies, roles, objectives, registers (clauses 4 to 7, 9.1) |
| [risk-assessment](plugins/devguard/skills/risk-assessment/SKILL.md) | Assesses and treats risks on your own criteria and prepares the Statement of Applicability (6.1, 8.2, 8.3) |
| [internal-audit](plugins/devguard/skills/internal-audit/SKILL.md) | Plans the internal audit, checks for gaps, writes checklists, drafts findings and the report (9.2) |
| [management-review](plugins/devguard/skills/management-review/SKILL.md) | Gathers the inputs, writes the agenda and drafts the minutes (9.3) |

Every skill works from the data you keep in devguard and names the records it rests on. It asks before every write and never approves, accepts or concludes anything. devguard refuses those decisions from an agent anyway.

## Install

**Claude Code**

```
/plugin marketplace add devguardch/skills
/plugin install devguard@devguard
```

Then run `/mcp` to sign in, and run a skill such as `/devguard:internal-audit`, or just ask "prepare our internal audit".

**Codex and the ChatGPT desktop app**

```
codex plugin marketplace add devguardch/skills
codex plugin add devguard@devguard
codex mcp login devguard
```

**Other clients:** connect devguard as described in [Connect your AI](https://docs.devguard.ch/settings/integrations/mcp), then add the skills: as zips from the [latest release](https://github.com/devguardch/skills/releases/latest) in claude.ai and Claude Desktop, or as the folders under [`plugins/devguard/skills`](plugins/devguard/skills) anywhere that reads `SKILL.md`.

## Requirements

- ISO/IEC 27001:2022 adopted in devguard.
- A paid devguard plan for writes. Read-only still gives you the checks and drafts. See [What your AI can change](https://docs.devguard.ch/settings/integrations/mcp#what-your-ai-can-change).
- With a token, give it **Read** on all areas and **Write** only where the skills you use need it. devguard refuses every other write.

  | Skill | Write on |
  | --- | --- |
  | isms-setup | Policies, Controls & frameworks, Organization structure, Tasks, Records, Assets, Vendors, Trainings |
  | risk-assessment | Risks, Proposals |
  | internal-audit | Audits, Proposals |
  | management-review | Processes, Records, Proposals |

Your ISMS data goes to the model your AI client uses, in that provider's region. If it has to stay in the EU or Switzerland, pick a client and model hosting that keeps it there.

## Releasing

Raise `version` in both `plugins/devguard/.claude-plugin/plugin.json` and `plugins/devguard/plugin.json`, then run `claude plugin tag plugins/devguard --push`. The release workflow publishes the zips. CI validates every push for Claude, ChatGPT and Codex.

## License

MIT, see [LICENSE](LICENSE).
