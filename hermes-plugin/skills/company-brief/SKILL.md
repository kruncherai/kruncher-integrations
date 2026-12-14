---
name: company-brief
description: Prepare a one-page brief on a company before a meeting, from its Kruncher report - what it does, traction, score against the firm's strategy, investors and relationships, open questions to ask.
---

# Company brief

A one-page brief to read before a meeting with a company the user tracks in
Kruncher.

## Procedure

1. Resolve the company with `search_companies` and take its `projectId`. If
   several match, ask which one.
2. Call `get_report` for that `projectId`. Keep the summary, the latest
   updates, the score and its reasons, and the most recent figures with their
   dates.
3. Call `get_relationships` for investors, customers, partners, competitors
   and the people the firm knows there.
4. Call `get_customer_context` to state, in one or two sentences, how the
   company fits the firm's investment strategy.
5. Call `get_notes` for the team's own notes on the company, if any.
6. Write the brief:
   - **The company** in two sentences.
   - **Traction**: the latest figures, each with its date.
   - **Fit**: the score and the reasons for it.
   - **Investors and relationships**: who backs it, who we know there.
   - **Recent changes** since the last analysis.
   - **Questions to ask**: three to five, drawn from the gaps and risks in
     the report.

## Pitfalls

- If the company is not in Kruncher, say so and offer to add it with
  `create_company`. Do not run a paid analysis without the user asking.
- Mark any figure older than twelve months as such.

## Verification

Every fact in the brief comes from a tool result in this run, and every
figure carries its date.
