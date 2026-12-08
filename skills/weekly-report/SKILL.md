---
name: weekly-report
description: Generate Cao Xi's (caoxicz) weekly engineering report in a fixed wiki format from the user's per-ticket notes plus live JIRA data. Use when the user says "我要生成上周的周报", "生成周报", "写周报", "weekly report", or asks for a report for a specific week. Saves each report as a Markdown file under this skill's reports/ directory.
version: 1.0.0
tags:
- skill
- weekly-report
- jira
- confluence
---

# Weekly Engineering Report

Produces a paste-ready weekly report for the wiki page
https://wiki.labcollab.net/confluence/display/EFDC/Weekly+Engineering+Report+-+Cao+Xi
and saves it to `reports/` next to this file.

## Step 1 — Resolve the week

- "上周" = the previous Monday–Friday relative to the current date. "本周" = current Monday–Friday.
- Explicit dates in the prompt always win.
- Compute from the real current date (run `date` if unsure) and state the resolved range, e.g. `Oct 19–23, 2026`. Double-check the weekday.

## Step 2 — Collect the user's per-ticket updates

The prompt normally contains the user's notes, one per ticket (often in Chinese). Extract:
- ticket key(s)
- the user's statement of progress/status
- any section hint (owned vs. handed off / supporting)

If the prompt has NO ticket notes, ask the user for them (optionally offer a draft from JIRA activity via
`(assignee = currentUser() OR reporter = currentUser() OR comment ~ "caoxicz") AND updated >= "<week start>" AND updated <= "<week end>"`),
but never invent progress.

## Step 3 — Pull every ticket from JIRA live (mandatory)

For each key, call `jira_get_issue` (dsai-mcp) with fields `summary, status, assignee, resolution, comment, updated`. Never reuse cached/remembered state.

- **Migrated tickets**: JIRA may return a different key (e.g. request BOC-2564 → response DEVICEOOBE-506). Use the NEW key and mark `(ex-OLD-KEY)`.
- Use the live `summary` verbatim as the title (keep original typos/case).
- Use comments to add concrete details (CR/Gerrit numbers, root cause, owner names, dates) — only facts that fall inside the report week, unless phrased as "Next:".

## Step 4 — Authority rule (CRITICAL)

The user's statements are AUTHORITATIVE.
- Write each item according to what the user said. You MAY add supporting detail from JIRA.
- You MUST NOT write anything that contradicts the user's statement (status, ownership, hand-off target, done/not-done).
- If JIRA disagrees with the user, keep the report as the user said, and list the mismatch in a short **FYI** section BELOW the report (outside the paste-ready block), so the user can decide whether to update JIRA.
- Never resolve Slack/JIRA user IDs by guessing; use real names from JIRA `displayName`.

## Step 5 — Classify sections

- **Owned / Leading**: tickets the user owns or drives (usually assignee = caoxicz, or the user describes doing the work).
- **Triage & Advisory Support**: tickets owned by someone else that the user triaged, tracked, bisected or handed off. Mention the owner's name in the update when known.
- If the user's notes indicate a section, follow the user.

## Step 6 — Format (fixed)

```
### Week of <Mon DD–DD, YYYY>

**Owned / Leading**
- <KEY> - <JIRA title>
  - <update 1>
  - <update 2 (optional, as many as needed)>
- <NEW-KEY> (ex-<OLD-KEY>) - <JIRA title>
  - <update>

**Triage & Advisory Support**
- <KEY> - <JIRA title>
  - <update, include owner name when relevant>
```

Writing rules:
- English. Concise: each sub-bullet 1 sentence (2 at most). No long background paragraphs.
- Strong verbs in Owned (Fixed, Root-caused, Implemented, Landed, Dropped…); support verbs in Triage (Tracked, Bisected, Handed off, Routed…).
- Status phrasing like "Code complete; pending merge." / "In progress." / "No progress this week."
- Order within a section: completed first, then in progress, then no progress.
- One ticket per bullet (do not merge keys into one bullet).

## Step 7 — Save and deliver

1. Save the paste-ready report (the block from `### Week of …` through the end of Triage, no FYI section) to:
   `~/.kiro/skills/weekly-report/reports/<YYYY-MM-DD>_to_<YYYY-MM-DD>.md` (Monday to Friday of the report week).
   If the file exists, overwrite it (it is a regeneration of the same week).
2. In chat, show: the report in a code block, then the FYI mismatch list (if any), then the saved file's absolute path.
3. Do NOT write to Confluence unless the user explicitly asks. When asked, insert the new week at the TOP of the page (reverse-chronological).

## Reference example (Oct 19–23, 2026)

See `reports/2026-10-19_to_2026-10-23.md` for an approved example of tone and format.
