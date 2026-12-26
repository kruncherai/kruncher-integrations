---
name: pipeline-digest
description: Write a short digest of the user's Kruncher pipeline - stage counts, companies that moved or were re-analysed, and the changes worth a partner's attention. Built for a scheduled job that delivers to a chat channel.
---

# Pipeline digest

A short, scannable summary of what changed in the user's Kruncher pipeline,
meant to be read on a phone. Works in a chat and as a scheduled job, for
example:

```bash
hermes cron create "0 8 * * 1" "Weekly Kruncher pipeline digest" \
  --skill kruncher:pipeline-digest --deliver slack
```

Hermes asks the user before each Kruncher tool runs, and a scheduled job has
nobody to answer. Before scheduling, have the user run the digest once in a
chat and choose Always for `get_dashboard_stats`, `list_project_stages`,
`list_projects` and `get_report`.

## Procedure

1. Call `get_dashboard_stats` for the stage counts.
2. Call `list_project_stages` to map stage ids to names. If the user named
   stages or a list (for example "Screening" or "Portfolio"), keep only
   those; otherwise use every active stage.
3. For each stage in scope, call `list_projects` with `projectStageId`,
   `sortBy: "updatedAt"` and `sortOrder: "desc"`, and a small
   `pageSize` (10 is enough).
4. For the companies updated since the last digest (one week if the job runs
   weekly, one day if daily), call `get_report` and keep only the
   score, the latest updates and the signals.
5. Write the digest:
   - One line with the stage counts.
   - Up to five companies that matter most this period: name, stage, one
     sentence on what changed, and the score when it moved.
   - Anything that needs a decision, flagged at the top.

## Pitfalls

- If Hermes refuses a tool in a scheduled run, say which tool needs approval.
  Do not retry it or write the digest from partial data.
- Read-only. Never call a tool with `confirm: true` from this skill.
- Keep it under about 200 words. Link to the company in Kruncher instead of
  pasting the report.
- If nothing changed in the period, say so in one line rather than padding.

## Verification

Each company and change in the digest appears in a tool result from this
run, and the period it covers is stated in the first line.
