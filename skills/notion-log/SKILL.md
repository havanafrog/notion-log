---
name: notion-log
description: Use when the user wants the current Claude Code session recorded in Notion - "노션에 정리", "노션에 저장해", "이 대화 기록해", "세이브포인트", "log this session to Notion", "save a checkpoint", "/notion-log". Keeps one row per session and appends a question / answer / summary savepoint inside that row's own database each time it runs.
---

# notion-log

Record the current session in Notion as **one row per session**, with a **savepoint
table inside that row's page**. Never one flat row per save.

```
Claude Work Log                       (parent database)
└ [row] notion-log plugin release     ← one session = one row
    Task / Date / Topic / Status / Session   = session metadata
    └ ▾ Savepoints                    (inline database inside the page)
       ┌───────┬────────────┬───────────┬─────────┐
       │ Time  │ Question   │ Answer    │ Summary │
       ├───────┼────────────┼───────────┼─────────┤
       │ 15:20 │ ...        │ ...       │ ...     │
       │ 16:05 │ ...        │ ...       │ ...     │
       └───────┴────────────┴───────────┴─────────┘
```

Works with a log database the user already has, in any language. Never assume the
column names are the ones in the examples — resolve them from the live schema.

## Requirements

A Notion MCP server must be connected (tool names look like `mcp__notion*__notion-search`).
If none is connected, stop and tell the user to run `/mcp` and connect Notion. Do not
write the log anywhere else.

## Step 0 — Identify the session

The session id is in the environment as `CLAUDE_CODE_SESSION_ID`. Read it, do not guess
it:

```
echo $CLAUDE_CODE_SESSION_ID
```

This id is the key that decides whether to create a new session row or append to an
existing one. If it is genuinely unavailable, fall back to matching the session row by
title and today's date, and say so in the final report.

## Step 1 — Resolve the parent database

Try these in order and stop at the first that works.

**a. Config file.** Read `~/.claude/notion-log.json` if it exists:

```json
{
  "data_source_url": "collection://<uuid>",
  "database_name": "Claude Code 작업로그",
  "sessions": {
    "<session-id>": {
      "page_id": "<session row page id>",
      "savepoints_data_source": "collection://<uuid>"
    }
  }
}
```

If `sessions[<current session id>]` is present, both lookups are already done — skip to
step 5.

**b. Search.** Look for an existing log database — do not create a duplicate of one the
user already keeps:

```
notion-search  query_type: "internal"  page_size: 5
  query: "Claude work log session log 작업로그 대화 로그"
```

Any result of `type: "database"` that plausibly holds session logs is a candidate. If
several look plausible, ask the user which one rather than guessing.

**c. Create.** Only when nothing exists. Name and column language should match the
user's language — this is the English default:

```
notion-create-database
  title: "Claude Work Log"
  schema: CREATE TABLE ("Task" TITLE, "Question" RICH_TEXT, "Summary" RICH_TEXT, "Insight" RICH_TEXT, "Topic" MULTI_SELECT('code':blue, 'config':gray, 'research':purple, 'debugging':red, 'docs':green, 'planning':yellow), "Status" SELECT('done':green, 'in progress':yellow, 'blocked':red), "Date" DATE, "Source" RICH_TEXT, "Session" RICH_TEXT)
```

Write the resolved `collection://` URL back to `~/.claude/notion-log.json` so later
sessions skip the search.

## Step 2 — Map session roles onto the real schema

Fetch the database (`notion-fetch` on its `collection://` URL) and read the
`<data-source-state>` schema. Match each **role** below to an existing property. Match on
meaning, not on exact string — the aliases are hints, not a whitelist.

| Role | Type | Aliases seen in the wild |
|---|---|---|
| title | title | Task, Name, Title, 과제, 제목, 주제 |
| question | text | Question, Ask, Request, 질문, 요청 |
| summary | text | Summary, What happened, Result, 답변 요약, 요약, 내용 |
| insight | text | Insight, Learning, Takeaway, 핵심 인사이트, 인사이트, 주요내용 |
| topic | multi_select | Topic, Tags, Labels, 주제, 태그, 분류 |
| status | select / status | Status, State, 상태, 진행 |
| date | date | Date, Day, 날짜, 일자 |
| source | text / url | Source, Repo, Project, 출처, 레포 |
| session | text | Session, Session ID, 세션 |

At this level the text roles describe the **whole session**, not one savepoint:
question = the session's overall ask, summary = cumulative outcome, insight = what is
worth re-reading months later. They are rewritten on every save, not appended to.

Rules:
- A role with no matching property is simply skipped. Never invent a property name in
  `notion-create-pages` — an unknown name is silently dropped or errors out.
- For `select` / `multi_select`, reuse an existing option whose meaning fits. Add a new
  option only when nothing fits, in the same language as the existing ones.
- If question / summary / insight are all missing, tell the user which columns are
  missing and offer to add them with `notion-update-data-source`. Never alter a schema
  without asking.

## Step 3 — Find or create the session row

Query the parent data source for a row whose session role equals `CLAUDE_CODE_SESSION_ID`:

```
notion-query-data-sources
  data_source_urls: ["collection://<parent>"]
  query: SELECT url, "과제" FROM "collection://<parent>" WHERE "세션" = ?
  params: ["<session id>"]
```

Use the resolved property names, not these. If a row exists, reuse it — never create a
second row for the same session.

If none exists, create it with `notion-create-pages` under
`parent: { type: "data_source_id", data_source_id: "<parent>" }`, filling the session
roles from step 2. Date properties are set through expanded keys:
`"date:<name>:start": "YYYY-MM-DD"`.

## Step 4 — Find or create the savepoint database

Fetch the session page. If it already contains a child database, reuse it — its
`collection://` URL is in the fetch output. Otherwise create one inside the page:

```
notion-create-database
  parent: { type: "page_id", page_id: "<session row page id>" }
  title: "Savepoints"
  schema: CREATE TABLE ("Time" TITLE, "Question" RICH_TEXT, "Answer" RICH_TEXT, "Summary" RICH_TEXT)
```

Match the parent database's language. Korean equivalent:

```
  title: "세이브포인트"
  schema: CREATE TABLE ("시각" TITLE, "질문" RICH_TEXT, "답변" RICH_TEXT, "요약" RICH_TEXT)
```

Savepoint roles resolve the same way as session roles:

| Role | Type | Aliases |
|---|---|---|
| time | title | Time, When, 시각, 시간 |
| question | text | Question, Ask, 질문 |
| answer | text | Answer, Response, Reply, 답변, 대답 |
| summary | text | Summary, Takeaway, Note, 요약 |

Cache the savepoint `collection://` URL under `sessions[<session id>]` in
`~/.claude/notion-log.json`.

## Step 5 — Append the savepoint

One savepoint per save. Write it yourself from the actual conversation — do not ask the
user to supply the fields. Write in the language the database already uses.

| Role | What goes in it | Length |
|---|---|---|
| time | `HH:MM` plus a short label of what this stretch covered. Clock time from the environment, never from memory. | ≤ 30 chars |
| question | What the user actually wanted in this stretch, in their framing. Merge follow-ups; drop false starts. | 1–2 sentences |
| answer | What was actually done or concluded. Name real files, commands, tools, errors. | 2–4 sentences |
| summary | The part worth re-reading — the non-obvious constraint, gotcha, or decision and its reason. If this stretch had none, say so plainly instead of padding. | 1–2 sentences |

Create it with `notion-create-pages` under
`parent: { type: "data_source_id", data_source_id: "<savepoint collection>" }`.

Cover only what happened **since the last savepoint**. Do not restate earlier savepoints.

The savepoint page body carries what the columns can't: the commands that worked, file
paths, links, and dead ends worth remembering. Read the
`notion://docs/enhanced-markdown-spec` resource before using any non-trivial Markdown.

Facts only. Do not record a conclusion the session never reached.

## Step 6 — Refresh the session row

After appending, update the session row with `notion-update-page` so the top level stays
an accurate summary of the whole session:

- title — refine if the session's real topic became clearer
- question / summary / insight — rewrite to cover the session so far
- topic — add options the new savepoint introduced
- status — `done` only if the work actually finished and was verified. Unfinished is
  in-progress; blocked names the blocker in the summary.

## Step 7 — Report

Return the session row URL and the savepoint count in one line. Nothing else.

## When to save

- Whenever the user asks, or runs `/notion-log`.
- On your own, at a natural checkpoint: a distinct piece of work finished and verified,
  a decision got made, or the conversation is about to turn to an unrelated topic.

Self-triggered saves stay quiet: one line of report, no interruption of the work in
progress. Do not save mid-task, do not save twice for the same stretch, and never save a
stretch with nothing durable in it. A `SessionEnd` hook cannot do this — hooks run
without Notion MCP access, so the save has to happen inside the conversation.

## Resumed sessions

`claude --resume` keeps the same session id, so a resumed conversation appends more
savepoints to the row it already has. That is intended. A genuinely new session gets a
new row even if the topic is the same.
