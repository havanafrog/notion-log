---
name: notion-log
description: Use when the user wants the current Claude Code conversation summarized and saved to Notion - "노션에 정리", "노션에 저장해", "이 대화 기록해", "log this to Notion", "/notion-log". Distills the session into 질문 / 답변 요약 / 핵심 인사이트 and appends a row to a Notion database, creating that database on first use.
---

# notion-log

Save this conversation to Notion as one row.

## Requirements

A Notion MCP server must be connected (tool names look like `mcp__notion*__notion-search`).
If none is connected, stop and tell the user to run `/mcp` and connect Notion — do not
write the log anywhere else.

## Steps

### 1. Find or create the database

Search for the log database:

```
notion-search  query: "Claude 대화 로그"  query_type: "internal"  page_size: 5
```

If a database named **Claude 대화 로그** comes back, fetch it to get its
`collection://<data_source_id>` URL and reuse it. Only create a new one when the search
genuinely returns nothing — never create a second copy.

Create (first use only):

```
notion-create-database
  title: "Claude 대화 로그"
  schema: CREATE TABLE ("제목" TITLE, "질문" RICH_TEXT, "답변 요약" RICH_TEXT, "핵심 인사이트" RICH_TEXT, "태그" MULTI_SELECT('코드':blue, '설정':gray, '리서치':purple, '디버깅':red, '문서':green, '기획':yellow), "상태" SELECT('완료':green, '진행중':yellow, '막힘':red), "날짜" DATE, "출처" RICH_TEXT, "세션" RICH_TEXT)
```

Keep the returned data source ID for step 3.

### 2. Distill the conversation

Write every field yourself from the actual session — do not ask the user to supply them.

| Field | What goes in it | Length |
|---|---|---|
| `제목` | The topic as a short noun phrase. Not a sentence. | ≤ 40 chars |
| `질문` | What the user actually wanted, in their framing. Merge follow-ups into one ask; drop the false starts. | 1–2 sentences |
| `답변 요약` | What was actually done or concluded. Name real files, commands, tools. | 2–4 sentences |
| `핵심 인사이트` | The part worth reading again in three months — the non-obvious constraint, gotcha, or decision and its reason. If the session had none, write `없음` rather than padding. | 1–3 sentences |
| `태그` | Existing options first; add a new one only when nothing fits. | 1–3 tags |
| `상태` | `완료` only if the work actually finished and was verified. `진행중` if more is planned. `막힘` if blocked — and name the blocker in `답변 요약`. | one |
| `출처` | Repo and branch, or the working directory. | short |
| `세션` | The Claude Code session ID, so the conversation can be reopened with `claude --resume <id>`. Omit if unknown — never guess one. | id |

Rules:
- Facts only. Do not invent a conclusion the session never reached.
- Unfinished work is `진행중` or `막힘`, never `완료`.
- Write in the user's language.

### 3. Write the row

```
notion-create-pages
  parent: { type: "data_source_id", data_source_id: "<from step 1>" }
  pages: [{ properties: { "제목": ..., "질문": ..., "답변 요약": ..., "핵심 인사이트": ..., "태그": [...], "상태": ..., "날짜": "YYYY-MM-DD", "출처": ..., "세션": ... }, content: "<full detail>" }]
```

Page body carries the detail the columns can't hold: the reasoning, the commands that
worked, file paths, links, dead ends worth remembering. Use Notion-flavored Markdown —
read the `notion://docs/enhanced-markdown-spec` resource before using any non-trivial
syntax.

Get today's date from the environment, not from memory.

### 4. Report

Return the created page URL in one line. Nothing else.

## Multiple topics

If the session covered several unrelated topics, create one row per topic in a single
`notion-create-pages` call. Do not merge unrelated work into a mushy single row — the
whole point is that a row is retrievable later.

## Updating instead of appending

If the user says this is a continuation of an earlier logged session, query the database
for that row by `제목` or `세션` and update it with `notion-update-page` rather than
creating a near-duplicate row.
