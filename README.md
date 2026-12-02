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

**Codex and the ChatGPT desktop app**

```
codex plugin marketplace add devguardch/skills
codex plugin add devguard@devguard
codex mcp login devguard
```

The ChatGPT desktop app reads the same setup: once the marketplace is added, you can also install devguard from its Plugins Directory.

**Other clients**

Connect your client to devguard as described in [Connect your AI](https://docs.devguard.ch/settings/integrations/mcp). Then add the skill:

- claude.ai and Claude Desktop: upload `internal-audit.zip` from the [latest release](https://github.com/devguardch/skills/releases/latest).
- ChatGPT on the web: add devguard as a custom MCP server under **Plugins**, then upload the skill under **Plugins**, **Skills**. ChatGPT offers skills on its Business, Enterprise, Healthcare and Edu plans.
- Any other client that reads the Agent Skills format: add the folder `plugins/devguard/skills/internal-audit`, a plain `SKILL.md`.

## Requirements

- A devguard organization with ISO/IEC 27001:2022 adopted.
- A connection that may write, which needs a paid devguard plan. See [What your AI can change](https://docs.devguard.ch/settings/integrations/mcp#what-your-ai-can-change). With read-only access, the checks and drafts still work, and you enter the audit and the findings yourself.
- If you connect with a token, give it **Read** on all areas and **Write** on **Audits** and **Proposals** only. devguard then refuses any other write, whatever the agent is told.

## Your data

The skill runs in your AI client. Your ISMS data goes to the model that client uses, under that provider's terms and in its region. If the data has to stay in the EU or in Switzerland, choose a client and model hosting that keeps it there.

## Releasing

1. Raise `version` in both manifests and commit: `plugins/devguard/.claude-plugin/plugin.json` for Claude, and `plugins/devguard/plugin.json` for ChatGPT and Codex.
2. Run `claude plugin tag plugins/devguard --push`. It validates the plugin, tags the commit `devguard--v<version>` and pushes the tag.
3. The release workflow publishes a GitHub release for the tag, with one zip per skill for the Claude apps.

## License

MIT, see [LICENSE](LICENSE).
