---
name: kruncher
description: Use Kruncher's tools to answer questions about the user's private-markets pipeline, companies, investors, funds and people. Covers how to find a company, read its report, follow relationships, and when a tool spends credits.
---

# Kruncher

Kruncher reads a firm's deal flow, documents and public signals and keeps one
record per company, investor, fund and person, scored against the firm's own
investment strategy. These tools read and update the signed-in user's
Kruncher workspace. Every tool acts with that user's own permissions.

## When to use

- The user names a company, investor, fund or person they track in Kruncher.
- The user asks about their pipeline, a stage, a list, or their portfolio.
- The user wants a report, a memo, a score, relationships or recent changes.
- The user asks to add a company or research a person.

## Procedure

1. **Resolve the name first.** Call `search_companies` (or `list_projects`
   with filters) to get the company's `projectId`. For investors use
   `list_investors`; for funds `list_funds`; for any company, fund, investor
   firm or person in the knowledge graph, `search_graph`.
2. **Read before you summarise.** Call `get_report` with the `projectId`.
   Ask only for the sections you need (`get_report_sections` lists them), and
   cite figures exactly as the report gives them, with their dates.
3. **Relationships.** `get_relationships` is the primary source for who
   invested, who the customers, partners and competitors are, and who the
   firm knows at a company. `get_entity_graph` and `get_portfolio_network`
   widen the view. Keep anything that only an external data source returned
   visibly separate and labelled as unverified.
4. **Pipeline questions.** `get_dashboard_stats` gives stage counts;
   `list_project_stages` and `get_filters` give the stage and list ids that
   `list_projects` filters on.
5. **The firm's context.** `get_customer_context` and `get_preferences`
   return the firm's investment focus and scoring criteria. Use them to say
   why a company does or does not fit.

## Writes and credits

- Tools that change data or spend credits (`create_company`,
  `generate_document`, `research_person`, `add_person`, `set_project_stage`,
  `manage_investment`, the `configure_*` tools and others) return a dry-run
  preview unless called with `confirm: true`. Run them with `confirm: true`
  only when the user asked for that action.
- A full company analysis (`create_company` with a website or documents)
  takes 15 to 20 minutes and uses credits. A bookmark
  (`projectType: projectNoAnalysis`) is free.
- `research_person` runs for up to 60 minutes; poll `get_person_research`
  by `task_id`.
- Some tools are limited to account owners. When a tool returns a Kruncher
  error, tell the user what it says. Do not guess limits, counts or causes it
  does not give.

## Pitfalls

- Do not invent a `projectId`, stage id or list id. Look them up.
- Do not merge an external data source's claim into Kruncher's own record as
  if it were confirmed.
- Reports can be large. Request sections instead of the whole report when
  the question is narrow.

## Verification

Every figure, score or relationship in the answer can be traced to a tool
result from this session, with the company name and date it came with.
