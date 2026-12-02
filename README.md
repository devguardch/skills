# devguard skills

Skills that let an AI agent work in [devguard](https://devguard.ch), the compliance platform, through its MCP server. People keep every decision: an agent drafts and proposes, and a person accepts it in devguard.

## Skills

### internal-audit

Prepares an ISO/IEC 27001:2022 internal audit (clause 9.2) from the ISMS you already keep in devguard:

1. the audit programme and plan, with the scope taken from your SoA and risk register;
2. a pre-audit gap check: missing or outdated evidence, policies without a control, overdue reviews, inactive integration checks;
3. a consistency check across policies, controls, risks and treatment actions;
4. checklists and interview questions for each area and role, with a proposed sample;
5. findings graded as major, minor, observation or opportunity for improvement, each proposed to devguard for a person to accept;
6. a draft of the audit report and the input for the management review (9.3).

What it never does: approve, accept, verify or conclude anything; write outside the audit and its proposals; write anything without asking first. Every finding names the devguard records it rests on.

## Install

**Claude Code**

```
/plugin marketplace add devguardch/skills
/plugin install devguard@devguard
```

Then run `/mcp` to sign in to devguard, and ask "prepare our internal audit" or run `/devguard:internal-audit`.

**Claude apps (claude.ai, Claude Desktop)**

Add devguard as a custom connector with the URL `https://app.devguard.ch/api/mcp/`. Then download `internal-audit.zip` from the [latest release](https://github.com/devguardch/skills/releases/latest) and upload it as a skill.

**Other clients**

Connect the devguard MCP server at `https://app.devguard.ch/api/mcp/`, then add the folder `plugins/devguard/skills/internal-audit` as a skill. It is a plain `SKILL.md` in the Agent Skills format.

## Requirements

- A devguard organization with ISO/IEC 27001:2022 adopted.
- Read and write access for the MCP connection, which needs a paid devguard plan. With read-only access, the checks and drafts still work, and you enter the audit and the findings yourself.

## Your data

The skill runs in your AI client. Your ISMS data goes to the model that client uses, under that provider's terms and in its region. If the data has to stay in the EU or in Switzerland, choose a client and model hosting that keeps it there.

## Releasing

1. Raise `version` in `plugins/devguard/.claude-plugin/plugin.json` and commit.
2. Run `claude plugin tag plugins/devguard --push`. It validates the plugin, tags the commit `devguard--v<version>` and pushes the tag.
3. The release workflow publishes a GitHub release for the tag, with one zip per skill for the Claude apps.

## License

MIT, see [LICENSE](LICENSE).
