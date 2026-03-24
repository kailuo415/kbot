# 🤖 Kbot Status

**Last Updated:** 2026-03-23
**Version:** OpenClaw (upgraded from Clawdbot 2026-03-23)

---

## 🧠 Who Am I?

Kbot is Kai's personal AI assistant, running on OpenClaw. I handle RevOps automation, Slack monitoring, Salesforce/Salesloft admin, and general assistant tasks.

---

## 🔌 Connected Services

| Service | Status | Notes |
|---|---|---|
| Salesforce | ✅ Connected | kai@telnyx.com, org: telnyx-prod |
| Salesloft | ✅ Connected | kai@telnyx.com, Admin |
| Slack | ✅ Connected | Bot in help-revops + squad-revenueops |
| Telegram | ✅ Connected | Direct DM + Help-Revops group |
| Jira | ✅ Connected | telnyx.atlassian.net, kai@telnyx.com |
| GitHub | ✅ Connected | kailuo415 |
| Gemini | ✅ Connected | Research tasks |
| Brave Search | ✅ Connected | Web search |

---

## ⚙️ Cron Jobs

| Job | Schedule | Description |
|---|---|---|
| account-ownership-check | Every 15 min | Processes daily account ownership transfer threads in help-revops |
| merge-requests-check | Every 15 min | Processes daily Salesforce merge request threads in help-revops |
| sfdc-auto-merge | Every 30 min (6am–11pm) | Auto-merges duplicate Salesforce accounts |
| sfdc-merge-daily-summary | 11:59pm daily | Posts daily merge summary to Slack |
| monthly-license-report | 1st of month, 9am | Posts license counts to squad-revenueops |

---

## 🛠️ Skills

| Skill | Description |
|---|---|
| account-transfer | Processes account ownership transfer requests from help-revops |
| auto-updater | Keeps Kbot and skills up to date |
| brave-search | Web search via Brave API |
| coding-agent | Delegates coding tasks to sub-agents |
| eow-review | End of Week review with Jira board sync (newly installed 2026-03-23) |
| gemini | Gemini CLI for research and generation |
| guru-mcp | Access Guru knowledge base via MCP |
| healthcheck | Security audits and hardening |
| humanizer | Makes AI-generated text sound more human |
| jira | Manage Jira issues via CLI |
| linkedin-cli | LinkedIn profile search and feed |
| marketo-lead-merge | Merge duplicate Marketo leads |
| mcporter | MCP server management |
| remind-me | Natural language reminders via cron |
| research | Deep research via Gemini (background) |
| revops-triage | Routes help-revops requests |
| salesforce-account-merge | Merge duplicate Salesforce accounts |
| salesforce-provisioning | Create/deactivate Salesforce users |
| salesloft-admin | Manage Salesloft users via REST API |
| self-improvement | Captures learnings and corrections |
| sfdc-user-creation | Create Salesforce users with correct config |
| skill-creator | Create and improve skills |
| slack | Slack message/reaction control |
| summarize | Summarize URLs, podcasts, files |
| video-frames | Extract frames from videos via ffmpeg |
| weather | Weather forecasts via wttr.in |

---

## 📎 Quick Links

- [Salesforce Merge Rules](MERGE-RULES.md)
- [Account Ownership ROE Rules](ROE-RULES.md)
- [RevOps Request Routing](REVOPS-ROUTING.md)

---

## 📝 Changelog

| Date | Change |
|---|---|
| 2026-03-23 | Upgraded Clawdbot → OpenClaw |
| 2026-03-23 | Added eow-review skill (from team-telnyx/revops-squad) |
| 2026-03-23 | Installed GitHub CLI (gh) on Mac Mini + Ubuntu VM |
| 2026-03-23 | Fixed Telegram Help-Revops group allowlist |
| 2026-03-23 | Created this status tracker |
