---
name: notion-log
description: Use when the user wants the current Claude Code session summarized and filed in Notion - "노션에 정리", "노션에 저장해", "이 대화 기록해", "log this session to Notion", "save this to my worklog", "/notion-log". Distills the session into question / summary / insight and writes one row to a Notion log database, adapting to whatever schema that database already has.
---

# notion-log

File the current session in Notion as one database row.

Works with a log database the user already has, in any language. Never assume the
column names are the ones in the examples below — resolve them from the live schema.

## Requirements

A Notion MCP server must be connected (tool names look like `mcp__notion*__notion-search`).
If none is connected, stop and tell the user to run `/mcp` and connect Notion. Do not
write the log anywhere else.

## Step 1 — Resolve the target database

Try these in order and stop at the first that works.

**a. Config file.** Read `~/.claude/notion-log.json` if it exists:

```json
{ "data_source_url": "collection://<uuid>", "database_name": "Claude Code 작업로그" }
```

Use `data_source_url` directly and skip to step 2.

**b. Search.** Look for an existing log database — do not create a duplicate of one the
user already keeps:

```
notion-search  query_type: "internal"  page_size: 5
  query: "Claude work log session log 작업로그 대화 로그"
```

Run one or two searches with the wording the user themselves used. Any result of
`type: "database"` that plausibly holds session logs is a candidate. If several look
plausible, ask the user which one rather than guessing.

**c. Create.** Only when nothing exists. Name and column language should match the
user's language — this is the English default:

```
notion-create-database
  title: "Claude Work Log"
  schema: CREATE TABLE ("Task" TITLE, "Question" RICH_TEXT, "Summary" RICH_TEXT, "Insight" RICH_TEXT, "Topic" MULTI_SELECT('code':blue, 'config':gray, 'research':purple, 'debugging':red, 'docs':green, 'planning':yellow), "Status" SELECT('done':green, 'in progress':yellow, 'blocked':red), "Date" DATE, "Source" RICH_TEXT, "Session" RICH_TEXT)
```

After resolving or creating, write `~/.claude/notion-log.json` with the
`collection://` URL so later sessions skip the search.

## Step 2 — Map roles onto the real schema

Fetch the database (`notion-fetch` on its id or `collection://` URL) and read the
`<data-source-state>` schema. Match each **role** below to an existing property.
Match on meaning, not on exact string — the aliases are hints, not a whitelist.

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

Rules:
- A role with no matching property is simply skipped. Never invent a property name in
  `notion-create-pages` — an unknown name is silently dropped or errors out.
- For `select` / `multi_select`, reuse an existing option whose meaning fits. Add a new
  option only when nothing fits, and keep it in the same language as the existing ones.
- If the schema is missing several core roles (question / summary / insight), tell the
  user which columns are missing and offer to add them with `notion-update-data-source`
  before writing. Do not alter a schema without asking.

## Step 3 — Distill the session

Write every field yourself from the actual conversation. Do not ask the user to supply
them. Write in the user's language, matching the language already used in the database.

| Role | What goes in it | Length |
|---|---|---|
| title | The session's topic as a short noun phrase. If Claude Code has a session name, use it. Not a sentence. | ≤ 40 chars |
| question | What the user actually wanted, in their framing. Merge follow-ups into one ask; drop the false starts. | 1–2 sentences |
| summary | What was actually done or concluded. Name real files, commands, tools. | 2–4 sentences |
| insight | The part worth reading again in three months — the non-obvious constraint, gotcha, or decision and its reason. If the session had none, say so plainly instead of padding. | 1–3 sentences |
| topic | Existing options first. | 1–3 |
| status | "done" only if the work actually finished and was verified. Unfinished is in-progress; blocked names the blocker in `summary`. | one |
| date | Today, read from the environment — never from memory. | ISO date |
| source | Repo and branch, or the working directory. | short |
| session | The Claude Code session id, so the conversation reopens with `claude --resume <id>`. Omit if unknown — never guess one. | id |

Facts only. Do not record a conclusion the session never reached.

## Step 4 — Write the row

```
notion-create-pages
  parent: { type: "data_source_id", data_source_id: "<resolved>" }
  pages: [{ icon: "<one emoji>", properties: { <resolved property names> }, content: "<detail>" }]
```

Date properties are set through expanded keys: `"date:<name>:start": "YYYY-MM-DD"`.

The page body carries what the columns can't: reasoning, the commands that worked, file
paths, links, and dead ends worth remembering. Match the body structure the existing
rows already use — fetch one row first if unsure. Read the
`notion://docs/enhanced-markdown-spec` resource before using any non-trivial Markdown.

## Step 5 — Report

Return the created page URL in one line. Nothing else.

## Multiple topics

If the session covered several unrelated topics, create one row per topic in a single
`notion-create-pages` call. Do not merge unrelated work into one mushy row — a row is
only useful if it is retrievable later.

## Updating instead of appending

If the user says this continues an earlier logged session, find that row by session id
or title with `notion-query-data-sources` and update it with `notion-update-page`
rather than creating a near-duplicate.
