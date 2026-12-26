# Kruncher for Hermes Agent

![Kruncher](assets/banner.png)

**The Knowledge Infrastructure for Private Markets**, inside your Hermes agent.

Kruncher reads your deal flow, data rooms and public signals and keeps one
record per company, investor, fund and person, scored against your own
investment strategy. This plugin connects Hermes to your Kruncher workspace, so
you can ask about your pipeline from Telegram, WhatsApp, Slack or the terminal,
and have Hermes send you a pipeline digest every Monday morning.

## What you can do

- **Ask about any company you track**: the report, the latest figures, the
  score against your strategy and the reasons for it, and what changed since
  the last analysis.
- **Follow relationships**: who invested, customers, partners, competitors,
  and who your firm knows at a company. Explore investors, funds and the
  people around them.
- **Work your pipeline**: stage counts, companies by stage or list, move a
  company to a new stage, add notes.
- **Add companies and run research**: bookmark a company, start a full
  analysis from its website or documents, research a founder or executive.
- **Funds**: read fund analyses, reported figures and holdings.
- **Documents**: generate a memo or teaser from your own Word or PowerPoint
  templates.

## Install

```bash
hermes plugins install kruncher
hermes plugins enable kruncher
hermes mcp login kruncher
```

`hermes mcp login kruncher` opens your browser to sign in with your Kruncher
account. On a server without a browser, Hermes prints a link to open on
another device. Start a new session, or run `/reload mcp`, and the tools load.

You need a Kruncher account. Don't have one?
[Book a demo at kruncher.ai](https://kruncher.ai).

## Skills

| Skill | What it does |
|---|---|
| `kruncher:kruncher` | How to look things up in Kruncher, read reports, and when a tool spends credits |
| `kruncher:pipeline-digest` | A short digest of what changed in your pipeline, for a chat or a scheduled job |
| `kruncher:company-brief` | A one-page brief on a company before a meeting |

A weekly digest to Slack every Monday at 08:00:

```bash
hermes cron create "0 8 * * 1" "Weekly Kruncher pipeline digest" \
  --skill kruncher:pipeline-digest --deliver slack
```

Hermes asks before each Kruncher tool runs, and a scheduled job has nobody to
answer. Before you schedule the digest, run it once in a chat and choose
**Always** for the four tools it reads with: `get_dashboard_stats`,
`list_project_stages`, `list_projects` and `get_report`.

## What to know before installing

- **Network**: every tool call goes to `https://mcp.kruncher.ai/mcp`, which
  calls the Kruncher API at `api.kruncher.ai` with your sign-in. The tool set
  is served by that server and can change without a new plugin version.
- **Your data**: tools read and change your Kruncher workspace with your
  own permissions. What a tool returns is sent to the model your Hermes
  uses.
- **Sign-in**: OAuth 2.1 with PKCE and dynamic client registration. Hermes
  stores and refreshes the token; this package holds no credentials and
  runs no local code.
- **Approvals**: the package marks the Kruncher server `trust: untrusted`, so
  Hermes itself asks you before a tool call runs. You can allow a tool once,
  for the session, or always. Keep tools that write or spend credits on
  **Once**.
- **Credits**: a full company analysis, person research, adding a person and
  some data-source lookups use Kruncher credits from your workspace. Every
  tool that writes or spends returns a preview unless the agent passes
  `confirm: true`. The package declares those costs, so Hermes shows them and
  asks before a chat goes past 20 credits.
- **Changes**: tools can create companies, move them between stages, add
  notes and investments, and change workspace settings such as stage
  automations, within what your Kruncher role allows.

## Support

support@kruncher.ai · [kruncher.ai](https://kruncher.ai)

## License

MIT
