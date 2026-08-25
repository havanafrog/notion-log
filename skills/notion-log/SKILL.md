---
name: notion-log
description: Use when the user wants the current Claude Code session recorded in Notion - "노션에 정리", "노션에 저장해", "이 대화 기록해", "세이브포인트", "log this session to Notion", "save a checkpoint", "/notion-log". Creates one row per session holding only date / status / topic, and appends the actual time / question / answer / summary log to a database inside that row's page.
---

# notion-log

Record the current session in Notion on two levels.

```
Claude Work Log                    (parent database — metadata only)
└ 🗂️ notion-log plugin release     ← one session = one row
    Task · Date · Status · Topic   ← the ONLY columns this skill writes
    │
    │  session <id> · source <repo>
    │  📦 Shipped     the URL, or the lines that install it
    │  📊 Progress    85%  ████████████████░░░░
    │  Stack learned
    │
    ├ ▾ Savepoints                 (a database inside the page — the real log)
    │     # · When · Kind · Question · Answer · Summary
    │
    │  Traps
    └  Next
```

**The parent row is an index, not a log.** Never write question / answer / summary text
into parent-database columns. That content belongs in the savepoint database inside the
page. Extra properties on the parent database are left untouched.

Works with a log database the user already has, in any language, on any Notion MCP
server. Never assume a column name, an option name, or a tool name is the one in the
examples — resolve all three from what is actually there.

## Requirements

A Notion MCP server must be connected. There is more than one kind, and they do not
share tool names. Read `reference/tools.md` and map every action in this skill onto the
tools the connected server actually exposes **before** starting. In short:

| Action | Connector-style | Raw-API-style |
|---|---|---|
| identify workspace + account | `notion-fetch` with id `self` | `API-get-self` |
| search | `notion-search` | `API-post-search` |
| read a page / database | `notion-fetch` | `API-retrieve-a-page`, `API-get-block-children` |
| create rows | `notion-create-pages` | `API-post-page` |
| update row properties | `notion-update-page` | `API-patch-page` |
| edit a page body | `notion-update-page` + `update_content` | `API-update-page-markdown` |
| create a database | `notion-create-database` | usually **absent** — see step 4 |
| set inline / edit schema | `notion-update-data-source` | `API-update-a-database` |
| set view columns + sort | `notion-update-view` | absent — skip it |
| query rows | `notion-query-data-sources` | `API-post-database-query` |

Those names are examples of two families, not a whitelist. Match on what a tool *does*.
If no Notion server is connected at all, stop and tell the user to run `/mcp`. Do not
write the log anywhere else.

## Step 0 — Identify the session

The session id is in the environment as `CLAUDE_CODE_SESSION_ID`. Read it, do not guess:

```
echo $CLAUDE_CODE_SESSION_ID            # bash
echo $env:CLAUDE_CODE_SESSION_ID        # PowerShell
```

It survives `--resume` and a restart, so both continue the same row.

## Step 0.5 — Confirm the workspace before writing anything

**Every run. This is the one step that is never skipped for speed.**

A session log contains whatever the session contained — job applications, salary
numbers, an unreleased product. Writing it into the wrong workspace is not undone by
deleting the page.

1. Call the identity tool (`notion-fetch` with id `self`, or `API-get-self`). It returns
   the workspace name and the authenticated account's email.
2. Say both back to the user in one line before the first write:
   `Notion: <workspace> · <email>`.
3. **If the email domain belongs to somewhere the user works — anything that is not a
   personal mail domain — stop and ask before writing.** Do not reason that the content
   looks harmless. The user knows what the content is; you may only be holding a summary
   of it.
4. If more than one Notion MCP server is connected, do not pick one. List them with
   their workspace and account and ask. Remember the answer for the rest of the session.
5. Creating a new database (step 1c) always needs explicit confirmation — it plants a
   permanent object wherever the connection happens to point.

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
      "savepoint_mode": "database",
      "savepoints_data_source": "collection://<uuid>"
    }
  }
}
```

`savepoint_mode` is `"database"` or `"table"` and decides how step 5 appends. On a cache
hit, read it and branch:

- `"database"` — `savepoints_data_source` must be non-null. Skip to step 5.
- `"table"` — savepoints live in a body table in the session page. Skip to step 5, table
  branch.
- missing, or `"database"` with a null data source — the entry is broken. Redo step 4
  instead of trusting it.

Never invent an extra key to explain a situation. A key nothing reads is a key nothing
acts on.

**b. Search.** Look for an existing log database — do not duplicate one the user already
keeps:

```
search  query: "Claude work log session log 작업로그 대화 로그"
```

Any result that is a database and plausibly holds session logs is a candidate. If
several look plausible, ask.

**c. Create.** Only when nothing exists, and only after step 0.5 confirmation. Metadata
columns only — this is the English default; match the user's language:

```
create-database
  title: "Claude Work Log"
  schema: CREATE TABLE ("Task" TITLE, "Date" DATE, "Status" SELECT('done':green, 'in progress':yellow, 'blocked':red), "Topic" MULTI_SELECT('code':blue, 'config':gray, 'research':purple, 'debugging':red, 'docs':green, 'planning':yellow))
```

Write the resolved database id back to `~/.claude/notion-log.json`.

## Step 2 — Map session roles onto the real schema

Fetch the database and read its schema. Match each **role** to an existing property by
meaning, not by exact string — the aliases are hints, not a whitelist.

| Role | Type | Aliases seen in the wild |
|---|---|---|
| title | title | Task, Name, Title, 과제, 제목, 주제 |
| date | date | Date, Day, 날짜, 일자 |
| status | select / status | Status, State, 상태, 진행 |
| topic | multi_select | Topic, Tags, Labels, 주제, 태그, 분류 |

These four are the whole parent row. Rules:

- A role with no matching property is skipped. Never invent a property name — an unknown
  name is silently dropped or errors out.
- Properties outside these four roles are left alone, however inviting their names look.
- For `select` / `multi_select`, reuse an existing option whose meaning fits. Add one
  only when nothing fits, in the language the existing options use.
- Never alter a schema without asking.

## Step 3 — Find or create the session row

Cache miss? Search for the session id, which lives in the first line of each session
page's body:

```
search  query: "<session id>"
```

Search is semantic, so a hit is a candidate, not proof. Fetch the top result and confirm
the session id appears **literally** in its body before reusing it — otherwise this
session's savepoints land on someone else's row.

If nothing matches, create a new row. Do **not** fall back to matching on title plus
today's date: two sessions on the same repo on the same day collide, and the loser gets
its log written into the winner's page.

```
create-pages
  parent: <parent database>
  pages: [{
    icon: "<one emoji>",
    properties: { <title/date/status/topic roles only> },
    content: "세션 `<session id>` · 출처 `<repo (branch)>`"
  }]
```

Date properties are set through expanded keys: `"date:<name>:start": "YYYY-MM-DD"`.

That first body line is the only place the session id and working directory are
recorded. It keeps them out of the columns while keeping the row searchable and
`claude --resume <id>` recoverable.

## Step 4 — Find or create the savepoint log

Fetch the session page. If it already holds a child database, reuse it. If it already
holds a savepoint body table, stay in table mode — do not migrate it mid-session.

**Preferred: a real database.** Create it inside the page:

```
create-database
  parent: { type: "page_id", page_id: "<session row page id>" }
  title: "Savepoints"
  schema: CREATE TABLE ("Time" TITLE, "When" DATE, "Seq" NUMBER, "Kind" SELECT('ask':blue, 'work':gray, 'decide':purple, 'blocked':red, 'solved':green), "Question" RICH_TEXT, "Answer" RICH_TEXT, "Summary" RICH_TEXT)
```

Then make it render in the page rather than as a link, and put the columns in reading
order:

```
update-data-source  data_source_id: "<new collection>"  is_inline: true
update-view  view_id: "<new view>"
  configure: SHOW "Time", "When", "Seq", "Kind", "Question", "Answer", "Summary"; SORT BY "Seq" ASC
```

Column order is a view setting, not schema. Without it the columns come out alphabetical
and the timestamp lands in the middle. If the server has no view tool, skip this — the
data is still correct, only the column order is not.

Match the parent database's language. Korean equivalent:

```
  title: "세이브포인트"
  schema: CREATE TABLE ("시각" TITLE, "일시" DATE, "순번" NUMBER, "유형" SELECT('질문':blue, '작업':gray, '결정':purple, '막힘':red, '해결':green), "질문" RICH_TEXT, "답변" RICH_TEXT, "요약" RICH_TEXT)
  configure: SHOW "시각", "일시", "순번", "유형", "질문", "답변", "요약"; SORT BY "순번" ASC
```

Cache `"savepoint_mode": "database"` and the data source id under
`sessions[<session id>]`.

### Degraded mode — when the server cannot create a database

Some servers cannot. On a raw-API server the give-away is:

```
400 Creating new databases with data sources is not supported in this endpoint
for API version 2025-09-03 and later. Use the Create Database API instead.
```

with no separate create-database tool to switch to. **Before accepting that, look for a
create-database tool under a different name** — connector-style servers have one, and
this error then means only that the wrong tool was tried.

If it genuinely does not exist, do not abandon the log. Fall back to a body table with a
**fixed header**, so later savepoints can find and extend it:

```
## 세이브포인트
<table fit-page-width="true" header-row="true">
<colgroup>
<col width="50"><col width="150"><col width="60"><col width="230"><col width="270">
</colgroup>
<tr><td>#</td><td>시각</td><td>유형</td><td>질문</td><td>답변·요약</td></tr>
</table>
```

Rules for table mode:

- The header row is a fixed string. Do not reword it between savepoints, or the next
  append cannot find the table.
- `seq` is the number of `<tr>` rows minus the header.
- Append by inserting one `<tr>` before `</table>`, never by rewriting the whole table.
- `when` merges into the `시각` cell as `MM-DD HH:MM`, since there is no date column.
- `answer` and `summary` merge into one cell, separated by ` — `.
- Cache `"savepoint_mode": "table"` and `"savepoints_data_source": null`.
- Report it once, at the end: the log is a table because this server cannot create
  databases, so sorting and the flow-chart query are unavailable.

### Savepoint roles

Resolve the same way as the session roles:

| Role | Type | Aliases |
|---|---|---|
| time | title | Time, Moment, 시각, 시간 |
| when | date (datetime) | When, Timestamp, Asked at, 일시, 일자 |
| seq | number | Seq, Order, No, 순번, 번호 |
| kind | select | Kind, Type, Step, 유형, 종류, 단계 |
| question | text | Question, Ask, 질문 |
| answer | text | Answer, Response, Reply, 답변, 대답 |
| summary | text | Summary, Takeaway, Note, 요약 |

`when`, `seq` and `kind` exist so the log can become a flow chart (step 8). An older
savepoint database missing them still works — offer to add them before drawing a chart.

## Step 5 — Append the savepoint

One savepoint per save. Write it from the actual conversation — do not ask the user to
supply the fields. Write in the language the database already uses.

| Role | What goes in it | Length |
|---|---|---|
| time | `HH:MM` plus a short label of what this stretch covered. Clock time from the environment, never from memory. | ≤ 30 chars |
| when | The moment the user asked, as a datetime with the machine's UTC offset — `date +%Y-%m-%dT%H:%M:%S%z`. Set `date:<name>:is_datetime` to `1`, or the time is dropped. | datetime |
| seq | Position in the session, 1-based. Read the highest existing `seq` and add one. | integer |
| kind | What this stretch *was*: a question asked, work done, a decision made, a blocker hit, a blocker cleared. One option, reused from the existing ones. | one |
| question | What the user actually wanted, in their framing. Merge follow-ups; drop false starts. | 1–2 sentences |
| answer | What was actually done or concluded. Name real files, commands, tools, errors. | 2–4 sentences |
| summary | The part worth re-reading — the non-obvious constraint, gotcha, or decision and its reason. If this stretch had none, say so plainly instead of padding. | 1–2 sentences |

Cover only what happened **since the last savepoint**. Do not restate earlier ones.

The savepoint page body carries what the columns can't: the commands that worked, file
paths, links, dead ends worth remembering.

Facts only. Do not record a conclusion the session never reached.

**After a compaction.** When the early session survives only as a summary, write the
savepoint from the summary and mark it — end the `summary` field with `요약본 기준`, or
`from a compacted summary`. Do not reconstruct exact commands, error strings, or file
paths the summary does not contain; a plausible command is a wrong one. If the summary
is too thin to state anything factual, write one coarse savepoint for the stretch rather
than several invented fine ones.

## Step 6 — Refresh the session row

Update the row's properties — metadata only:

- title — refine if the session's real topic became clearer
- topic — add options the new savepoint introduced
- status — `done` only if the work finished and was verified; unfinished is in-progress;
  blocked names the blocker in the savepoint's summary

Do not write a text summary into the parent row. The savepoints are the summary.

Then refresh the standing sections, in this order:

| Section | Where | Form | Cap |
|---|---|---|---|
| Shipped | Callout, directly under the session line | Only when the session produced something someone else can now run or open. Name and version, then **the thing itself**: the live URL for a page or deploy, the install lines for a plugin, package or CLI, the clone line for a repo. Commands in a code block so they copy cleanly. Omit the callout entirely when nothing shipped. | 4 lines |
| Progress | Callout, under Shipped | `**Progress 85%**` and a twenty-cell bar on one line, what is left on the next. | 2 lines |
| Stack learned | Above the savepoint log | Two-column table: area → the part that was **non-obvious**. Not an inventory of everything touched. | 5 rows |
| *(savepoint log)* | — | The database, or the body table in degraded mode. | — |
| Traps | Directly after the savepoint log | Two-column table: symptom → what to do. Merges what blocked this session with what would bite the next person; a blocker and its workaround are one row. Quote the real error string in the symptom. | 6 rows |
| Next | Last | One line each, concrete enough to start cold. Deliberate deferrals belong here with their reason. | 3 lines |

The flow chart (step 8), when it exists, goes between the savepoint log and Traps. Traps
and Next are positioned relative to the savepoint log, which always exists — never
relative to the flow chart, which usually does not.

The order is deliberate: the thing you can use, how far it got, what it taught — then the
log for whoever needs the detail.

**The percentage is your judgement, and it is about the session's goal, not the number of
savepoints.** Weigh what the user set out to do against what is verified done. Shipped
and verified is not 100% while Next still holds real work; a session that only explored
is not 50% because it ran long. Say what the missing percent *is* — a bar with no named
remainder is decoration.

Use the user's language for the headings. Rewrite each section in place so it stays
current rather than becoming an append-only pile.

When a section is at its cap, drop the weakest row instead of growing it — a trap that is
now obvious, a next step that got done. Skip a section rather than padding it; an empty
Next is information too.

### Writing rules that quietly break things

**Never `\u`-escape non-ASCII.** Send Korean, Japanese, Chinese and accented text as
UTF-8 literals in the payload. Hand-written escapes drop and swap syllables — `망가뜨렸다`
comes back as `망가똸다`, `됐습니다` as `됈습니다` — and the result looks like a Notion bug.
It is not. After any write containing non-ASCII text, fetch the page back and read the
affected lines. This corruption is invisible unless it is looked at.

**Notion stores tables as `<table><tr><td>` HTML, not as Markdown pipes.** A patch whose
`old_str` is in pipe form never matches, and the failure is silent — no error, no change.
To edit a table, match on the **cell text alone**, not on a row of markup, or rewrite the
whole table with a full-content replace. When replacing a page's whole content, include
the savepoint database's block tag in the replacement, or the database is dropped.

**Split large writes.** Refreshing all six sections in one payload can exceed what the
write tool parses, and it surfaces as `could not be parsed as JSON` rather than as a size
error. Write one section per call.

Table cells take rich text only — write code as `` `backticks` ``, never `<code>`, which
is escaped and shows up as literal tag text. For the two-column tables, set widths so the
symptom column does not squeeze the remedy:

```
<table fit-page-width="true" header-row="true">
<colgroup>
<col width="330">
<col width="430">
</colgroup>
```

## Step 7 — Report

One line: the session row URL and the savepoint count.

Add a second line **only** when something did not go the way this skill describes —
degraded mode was used, a role had no matching property, a view tool was missing, a
write had to be retried. Name the deviation and its consequence, nothing else. Silence
here is what turned one wrong tool call into "this MCP cannot create databases" for a
whole session.

## Step 8 — Flow chart (only when asked)

When the user wants the session drawn — "flow chart", "다이어그램", "흐름도" — build it
from the savepoint rows, not from memory:

```
query  SELECT "순번", "시각", "유형", "요약" FROM "<savepoints>" ORDER BY "순번"
```

In degraded mode, read the rows out of the body table instead.

Write a Mermaid code block into the session page. Notion renders it as a diagram:

````
```mermaid
flowchart TD
  n1["1 · GitHub MCP 로컬 연결"]:::solved --> n2["2 · 로그 구조 표준 재정립"]:::decide
  n2 --> n3["3 · v0.2.0 배포"]:::work
  classDef ask fill:#dbeafe,stroke:#3b82f6
  classDef work fill:#f3f4f6,stroke:#9ca3af
  classDef decide fill:#ede9fe,stroke:#8b5cf6
  classDef blocked fill:#fee2e2,stroke:#ef4444
  classDef solved fill:#dcfce7,stroke:#22c55e
```
````

Rules:

- Node label is `<seq> · <the label part of time>`. Keep it short — detail is one click
  away in the row.
- Node class comes from `kind`, so blockers and decisions are visible at a glance.
- Default edge is `seq` order. Draw a branch only where the conversation actually
  branched — a `blocked` node that a later node resolves gets a dashed edge (`n3 -.-> n7`)
  rather than being forced back into the line.
- Replace the previous chart rather than appending a second one.
- Put it under its own heading between the savepoint log and Traps.

## When to save

- Whenever the user asks, or runs `/notion-log`.
- On your own, at a natural checkpoint: a distinct piece of work finished and verified, a
  decision made, or the conversation about to turn to an unrelated topic.

Self-triggered saves stay quiet: one line, no interruption. Do not save mid-task, do not
save twice for the same stretch, never save a stretch with nothing durable in it. A
`SessionEnd` hook cannot do this — hooks run without Notion MCP access, so the save has
to happen inside the conversation.

## Reference

`reference/tools.md` — the two MCP tool families side by side, and what to do when a
capability is missing.
