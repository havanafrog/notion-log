---
name: notion-log
description: Use when the user wants the current Claude Code session recorded in Notion - "노션에 정리", "노션에 저장해", "이 대화 기록해", "세이브포인트", "log this session to Notion", "save a checkpoint", "/notion-log". Creates one row per session holding only date / status / topic, and appends the actual time / question / answer / summary log to a database inside that row's page.
---

# notion-log

Record the current session in Notion on two levels.

```
Claude Work Log                       (parent database — metadata only)
└ 🗂️ notion-log plugin release        ← one session = one row
    Task · Date · Status · Topic      ← the ONLY columns this skill writes
    │
    │  session <id> · source <repo>
    │  📦 Shipped — the URL, or the two lines that install it
    │  📊 85%  ████████████████░░░░    ← progress callout
    │  Stack learned                   ← the payoff goes first
    │
    ├ ▾ Savepoints                    (inline database inside the page — the real log)
       ┌───┬──────────────────┬────────┬───────┬──────────┬────────┬─────────┐
       │ # │ When             │ Kind   │ Time  │ Question │ Answer │ Summary │
       ├───┼──────────────────┼────────┼───────┼──────────┼────────┼─────────┤
       │ 1 │ 2026-08-24 15:20 │ ask    │ 15:20 │ ...      │ ...    │ ...     │
       │ 2 │ 2026-08-24 16:05 │ decide │ 16:05 │ ...      │ ...    │ ...     │
       └───┴──────────────────┴────────┴───────┴──────────┴────────┴─────────┘
    │
    └ Flow chart · Traps · Next
```

**The parent row is an index, not a log.** Never write question / answer / summary text
into parent-database columns. That content belongs in the savepoint database inside the
page. If the parent database has extra text properties, leave them untouched.

Works with a log database the user already has, in any language. Never assume the column
names are the ones in the examples — resolve them from the live schema.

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

It is the key that decides whether to create a new session row or append to an existing
one. It survives `--resume` and a restart of Claude Code, so both continue the same row.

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

**c. Create.** Only when nothing exists. Metadata columns only — this is the English
default; match the user's language:

```
notion-create-database
  title: "Claude Work Log"
  schema: CREATE TABLE ("Task" TITLE, "Date" DATE, "Status" SELECT('done':green, 'in progress':yellow, 'blocked':red), "Topic" MULTI_SELECT('code':blue, 'config':gray, 'research':purple, 'debugging':red, 'docs':green, 'planning':yellow))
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
| date | date | Date, Day, 날짜, 일자 |
| status | select / status | Status, State, 상태, 진행 |
| topic | multi_select | Topic, Tags, Labels, 주제, 태그, 분류 |

These four are the whole parent row. Rules:

- A role with no matching property is simply skipped. Never invent a property name in
  `notion-create-pages` — an unknown name is silently dropped or errors out.
- Properties outside these four roles are left alone, even if their names look inviting.
- For `select` / `multi_select`, reuse an existing option whose meaning fits. Add a new
  option only when nothing fits, in the same language as the existing ones.
- Never alter a schema without asking.

## Step 3 — Find or create the session row

Cache miss? Find the row by searching for the session id, which lives in the first line
of each session page's body:

```
notion-search  query_type: "internal"  query: "<session id>"
```

The search is semantic, so a hit is a candidate, not proof. Fetch the top result and
confirm the session id literally appears in its body before reusing it — otherwise you
will append this session's savepoints to someone else's row. If nothing matches, fall
back to title plus today's date. If a row does match, reuse it — never create a second
row for the same session.

To create one:

```
notion-create-pages
  parent: { type: "data_source_id", data_source_id: "<parent>" }
  pages: [{
    icon: "<one emoji>",
    properties: { <title/date/status/topic roles only> },
    content: "세션 `<session id>` · 출처 `<repo (branch)>`"
  }]
```

Date properties are set through expanded keys: `"date:<name>:start": "YYYY-MM-DD"`.

That first body line is the only place the session id and the working directory are
recorded — it keeps them out of the columns while still making the row searchable and
`claude --resume <id>` recoverable.

## Step 4 — Find or create the savepoint database

Fetch the session page. If it already contains a child database, reuse it — its
`collection://` URL is in the fetch output. Otherwise create one inside the page.

**The savepoint log is a database. Never fall back to a table in the page body.** The
tool is `notion-create-database` — not `create-a-data-source`, which refuses to create
new databases and whose failure has been mistaken for "this MCP cannot create databases".
If `notion-create-database` really is missing from the connected server, stop and say so.
A body table is not a substitute: it cannot be sorted, queried for the next `seq`, or
read back by the flow chart in step 8.

```
notion-create-database
  parent: { type: "page_id", page_id: "<session row page id>" }
  title: "Savepoints"
  schema: CREATE TABLE ("Time" TITLE, "When" DATE, "Seq" NUMBER, "Kind" SELECT('ask':blue, 'work':gray, 'decide':purple, 'blocked':red, 'solved':green), "Question" RICH_TEXT, "Answer" RICH_TEXT, "Summary" RICH_TEXT)
```

Then make it render in the page instead of as a link, and put its columns in reading
order — the create response carries the new view's `view://` id:

```
notion-update-data-source  data_source_id: "<new collection>"  is_inline: true
notion-update-view  view_id: "<new view>"
  configure: SHOW "Time", "When", "Seq", "Kind", "Question", "Answer", "Summary"; SORT BY "Seq" ASC
```

Column order is a view setting, not schema, so it has to be set separately — otherwise
the columns come out alphabetical and the timestamp lands somewhere in the middle.

Leave the rest of the view alone. There is no column-width directive, and `WRAP CELLS`
is not the substitute — wrapping three long text columns turns every row into a
paragraph and the table swallows the page. Truncated cells are the right default here;
the full text is one click away in the row. Widths are the user's to drag.

Match the parent database's language. Korean equivalent:

```
  title: "세이브포인트"
  schema: CREATE TABLE ("시각" TITLE, "일시" DATE, "순번" NUMBER, "유형" SELECT('질문':blue, '작업':gray, '결정':purple, '막힘':red, '해결':green), "질문" RICH_TEXT, "답변" RICH_TEXT, "요약" RICH_TEXT)
  configure: SHOW "시각", "일시", "순번", "유형", "질문", "답변", "요약"; SORT BY "순번" ASC
```

Savepoint roles resolve the same way as session roles:

| Role | Type | Aliases |
|---|---|---|
| time | title | Time, Moment, 시각, 시간 |
| when | date (datetime) | When, Timestamp, Asked at, 일시, 일자 |
| seq | number | Seq, Order, No, 순번, 번호 |
| kind | select | Kind, Type, Step, 유형, 종류, 단계 |
| question | text | Question, Ask, 질문 |
| answer | text | Answer, Response, Reply, 답변, 대답 |
| summary | text | Summary, Takeaway, Note, 요약 |

`when`, `seq` and `kind` exist so the log can be turned into a flow chart later
(step 8). An older savepoint database missing them still works — those roles are just
skipped — but offer to add them before drawing a chart.

Cache the savepoint `collection://` URL under `sessions[<session id>]` in
`~/.claude/notion-log.json`.

## Step 5 — Append the savepoint

One savepoint per save. Write it yourself from the actual conversation — do not ask the
user to supply the fields. Write in the language the database already uses.

| Role | What goes in it | Length |
|---|---|---|
| time | `HH:MM` plus a short label of what this stretch covered. Clock time from the environment, never from memory. | ≤ 30 chars |
| when | The moment the user asked, as a datetime with the machine's UTC offset — `date +%Y-%m-%dT%H:%M:%S%z`. Set `date:<name>:is_datetime` to `1`, or the time is dropped. | datetime |
| seq | Position in the session, 1-based. Read the highest existing `seq` in this savepoint database and add one. | integer |
| kind | What this stretch *was*: a question asked, work done, a decision made, a blocker hit, a blocker cleared. One option, reused from the existing ones. | one |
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

After appending, update the session row with `notion-update-page` — metadata only:

- title — refine if the session's real topic became clearer
- topic — add options the new savepoint introduced
- status — `done` only if the work actually finished and was verified. Unfinished is
  in-progress; blocked names the blocker in the savepoint's summary.

Do not write a text summary into the parent row. The savepoints are the summary.

Then refresh the standing sections. They are not a narrative — the savepoints already are
that. They are what someone reopening this row in three months needs, and they only stay
useful while they stay short:

| Section | Where | Form | Cap |
|---|---|---|---|
| Shipped | Callout, directly under the session line | Only when the session produced something someone else can now run or open. Name and version, then **the thing itself**: the live URL for a page or deploy, the install lines for a plugin, package or CLI, the clone line for a repo. Put the commands in a code block so they copy cleanly. Omit the whole callout when the session shipped nothing. | 4 lines |
| Progress | Callout, under Shipped | `**Progress 85%**  `` `████████████████░░░░` ``` on one line, what is left on the next. Twenty cells, one per 5%. | 2 lines |
| Stack learned | **Above** the savepoint database | Two-column table: area → the part that was **non-obvious**. Not an inventory of everything touched. | 5 rows |
| Traps | After the flow chart | Two-column table: symptom → what to do. Merges what blocked this session with what would bite the next person — a blocker and its workaround are one row, not two entries in two sections. Quote the real error string in the symptom. | 6 rows |
| Next | Last | One line each, concrete enough to start cold. Deliberate deferrals belong here with their reason. | 3 lines |

The order is deliberate: the thing you can use, how far it got, what it taught — then the
log for whoever needs the detail. Someone reopening this row usually wants the URL or the
install line, and should not have to scroll for it.

**The percentage is your judgement, and it is about the session's goal, not the number of
savepoints.** Weigh what the user actually set out to do against what is verified done.
Shipped and verified is not 100% while the Next list still has real work in it; a session
that only explored and decided nothing is not 50% because it ran long. Say what the
missing percent *is* — a bar with no named remainder is decoration.

Use the user's language for the headings. Rewrite each section in place with
`update_content` so it stays current rather than becoming an append-only pile.

For the two tables, set widths so the symptom column does not squeeze the remedy:

```
<table fit-page-width="true" header-row="true">
<colgroup>
<col width="330">
<col width="430">
</colgroup>
```

Table cells take rich text only — write code as `` `backticks` ``, never `<code>`, which
is escaped and shows up as literal tag text.

When a section is at its cap, drop the weakest row instead of growing the list — a trap
that is now obvious, or a next step that got done. Skip a section entirely rather than
padding it; an empty "Next" is information too.

## Step 7 — Report

Return the session row URL and the savepoint count in one line. Nothing else.

## Step 8 — Flow chart (only when asked)

When the user wants the session drawn — "flow chart", "다이어그램", "흐름도", "그림으로
보여줘" — build it from the savepoint rows, not from memory:

```
notion-query-data-sources
  query: SELECT "순번", "시각", "유형", "요약" FROM "collection://<savepoints>" ORDER BY "순번"
```

Write a Mermaid code block into the session page. Notion renders Mermaid code blocks as
diagrams, so this needs no image and stays editable:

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

- Node label is `<seq> · <the label part of time>`. Keep it short — the detail is one
  click away in the row.
- Node class comes from `kind`, so blockers and decisions are visible at a glance.
- Default edge is `seq` order. Draw a branch only where the conversation actually
  branched — a `blocked` node that a later node resolves gets a dashed edge
  (`n3 -.-> n7`) instead of being forced back into the line.
- Replace the previous chart rather than appending a second one: `notion-update-page`
  with `update_content`, matching the old ```mermaid block.
- Put it under its own heading at the end of the session page, below the savepoint
  database.

## When to save

- Whenever the user asks, or runs `/notion-log`.
- On your own, at a natural checkpoint: a distinct piece of work finished and verified,
  a decision got made, or the conversation is about to turn to an unrelated topic.

Self-triggered saves stay quiet: one line of report, no interruption of the work in
progress. Do not save mid-task, do not save twice for the same stretch, and never save a
stretch with nothing durable in it. A `SessionEnd` hook cannot do this — hooks run
without Notion MCP access, so the save has to happen inside the conversation.
