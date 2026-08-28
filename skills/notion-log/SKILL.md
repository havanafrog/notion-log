---
name: notion-log
description: Use when the user wants the current Claude Code session recorded in Notion - "노션에 정리", "노션에 저장해", "이 대화 기록해", "세이브포인트", "log this session to Notion", "save a checkpoint", "/notion-log". Creates one row per session holding only date / status / topic, and appends the actual time / question / answer / summary log to a database inside that row's page.
---

# notion-log

Record the current session in Notion on two levels.

```
Claude Work Log                   (parent database — metadata only)
└ 🗂️ notion-log plugin release    ← one session = one row · Task·Date·Status·Topic
    session <id> · source <repo>  ← the only columns this skill writes
    📦 Shipped · 📊 Progress · Stack learned
    ▾ Savepoints                  (a database inside the page — the real log)
        # · When · Kind · Question · Answer · Summary
    Traps · Next
```

**The parent row is an index, not a log.** Never write question / answer / summary text
into parent-database columns. That belongs in the savepoint database inside the page.
Extra properties on the parent database are left untouched.

Works with a log database the user already has, in any language, on any Notion MCP
server. Never assume a column name, an option name, or a tool name is the one in the
examples — resolve all three from what is actually there.

## Requirements

A Notion MCP server must be connected. There is more than one kind and they share no
tool names, so this skill names *actions*, not tools. **Read `reference/tools.md` and map
every action onto the tools the connected server exposes before starting.** Do not
pattern-match on the server's prefix to decide Notion is available — list the tools and
match on what they do. If none is connected, stop and tell the user to run `/mcp`. Do not
write the log anywhere else.

## Step 0 — Identify the session

The session id is in the environment as `CLAUDE_CODE_SESSION_ID`. Read it, do not guess:

```
echo $CLAUDE_CODE_SESSION_ID            # bash
echo $env:CLAUDE_CODE_SESSION_ID        # PowerShell
```

It survives `--resume` and a restart, so both continue the same row.

## Step 0.5 — Confirm the workspace before writing anything

**Every run. This is the one step never skipped for speed.**

A session log contains whatever the session contained — job applications, salary numbers,
an unreleased product. Writing it into the wrong workspace is not undone by deleting the
page.

1. Call the identity action (`notion-fetch` with id `self`, or `API-get-self`). It
   returns the workspace name and the authenticated account's email.
2. Say both back in one line before the first write: `Notion: <workspace> · <email>`.
3. **If the email domain belongs to somewhere the user works — anything that is not a
   personal mail domain — stop and ask.** Do not reason that the content looks harmless.
   The user knows what the content is; you may only be holding a summary of it.
4. If more than one Notion MCP server is connected, do not pick one. List them with
   workspace and account and ask. Remember the answer for the session.
5. Creating a new database (step 1c) always needs explicit confirmation — it plants a
   permanent object wherever the connection happens to point.

**Read the capability list in the same response.** Connector-style servers return
`current_tool_access`, which states outright whether `create_database` is available and
whether `query_data_sources` is metered on this plan. Use it rather than discovering a
missing capability from a 400 three steps later:

- `create_database` unavailable → stop and say so. The savepoint log is a database; a
  table pasted into the page body cannot be sorted, cannot be queried for the next `seq`,
  and cannot be read back by the flow chart. Half a log is worse than a clear refusal.
- `query_data_sources` metered → budget one query per save (the `seq` lookup) and one
  more only when a flow chart is actually requested.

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

A cache entry for the current session with both ids present means both lookups are done —
skip to step 5. If `savepoints_data_source` is null or missing, the entry is broken: redo
step 4 rather than trusting it. Never invent an extra key to explain a situation; a key
nothing reads is a key nothing acts on.

**b. Search.** Look for an existing log database — do not duplicate one the user keeps:

```
search  query: "Claude work log session log 작업로그 대화 로그"
```

Any result that is a database and plausibly holds session logs is a candidate. If several
look plausible, ask.

**c. Create.** Only when nothing exists, and only after step 0.5 confirmation. Metadata
columns only. This is the English default — match the user's language:

```
create-database
  title: "Claude Work Log"
  schema: CREATE TABLE ("Task" TITLE, "Date" DATE, "Status" SELECT('done':green, 'in progress':yellow, 'blocked':red), "Topic" MULTI_SELECT('code':blue, 'config':gray, 'research':purple, 'debugging':red, 'docs':green, 'planning':yellow))
```

Write the resolved id back to `~/.claude/notion-log.json`.

## Step 2 — Map session roles onto the real schema

Fetch the database and read its schema. Match each **role** to an existing property by
meaning, not by exact string — the aliases are hints, not a whitelist.

| Role | Type | Aliases seen in the wild |
|---|---|---|
| title | title | Task, Name, Title, 과제, 제목, 주제 |
| date | date | Date, Day, 날짜, 일자 |
| status | select / status | Status, State, 상태, 진행 |
| topic | multi_select | Topic, Tags, Labels, 주제, 태그, 분류 |

These four are the whole parent row.

- A role with no matching property is skipped. Never invent a property name — an unknown
  name is silently dropped or errors out.
- Properties outside these four roles are left alone, however inviting their names look.
- For `select` / `multi_select`, reuse an existing option whose meaning fits. Add one only
  when nothing fits, in the language the existing options use.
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
today's date: two sessions on the same repo on the same day collide, and the loser's log
is written into the winner's page.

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

That first body line is the only place the session id and working directory are recorded.
It keeps them out of the columns while keeping the row searchable and
`claude --resume <id>` recoverable.

## Step 4 — Find or create the savepoint database

Fetch the session page. If it already holds a child database, reuse it. Otherwise create
one inside the page:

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

Column order is a view setting, not schema; without it the columns come out alphabetical
and the timestamp lands in the middle. No view action on this server? Skip it — the data
is still correct, only the order is not.

Match the parent database's language: with a Korean parent, the columns are
시각 / 일시 / 순번 / 유형 / 질문 / 답변 / 요약 and the options 질문·작업·결정·막힘·해결.

Cache the new data source id under `sessions[<session id>]`.

Savepoint roles resolve the same way as the session roles:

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
database missing them still works — offer to add them before drawing a chart.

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

**After a compaction**, when the early session survives only as a summary: write the
savepoint from the summary and end its `summary` field with `요약본 기준` / `from a
compacted summary`. Do not reconstruct commands, error strings, or file paths the summary
does not contain — a plausible command is a wrong one. If the summary is too thin for
anything factual, write one coarse savepoint rather than several invented fine ones.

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
| Shipped | Callout, under the session line | Only when the session produced something someone else can run or open. Name and version, then **the thing itself**: the live URL for a page or deploy, the install lines for a plugin or CLI, the clone line for a repo. Commands in a code block so they copy cleanly. Omit the callout entirely when nothing shipped. | 4 lines |
| Progress | Callout, under Shipped | `**Progress 85%**` and a twenty-cell bar on one line, what is left on the next. | 2 lines |
| Stack learned | Above the savepoint database | Two-column table: area → the part that was **non-obvious**. Not an inventory of everything touched. | 5 rows |
| *(savepoint database)* | — | — | — |
| Traps | Directly after the savepoint database | Two-column table: symptom → what to do. Merges what blocked this session with what would bite the next person; a blocker and its workaround are one row. Quote the real error string in the symptom. | 6 rows |
| Next | Last | One line each, concrete enough to start cold. Deliberate deferrals belong here with their reason. | 3 lines |

The flow chart, when it exists, goes between the savepoint database and Traps. Traps and
Next are anchored to the savepoint database, which always exists — never to the flow
chart, which usually does not. The order is deliberate: the thing you can use, how far it
got, what it taught, then the log for whoever needs the detail.

**The percentage is your judgement, about the session's goal, not the savepoint count.**
Shipped and verified is not 100% while Next still holds real work; a session that only
explored is not 50% because it ran long. Say what the missing percent *is* — a bar with no
named remainder is decoration.

Use the user's language for headings. Rewrite each section in place so it stays current
rather than becoming an append-only pile. At a cap, drop the weakest row instead of
growing the list. Skip a section rather than padding it; an empty Next is information too.

### Failures that are silent

- **Never `\u`-escape non-ASCII.** Send CJK and accented text as UTF-8 literals. Hand-written
  escapes drop and swap syllables — `망가뜨렸다` comes back as `망가똸다` — and it reads as a
  Notion bug. It is not. **After any write containing non-ASCII, fetch the page back and
  read those lines.** This corruption is invisible unless it is looked at.
- **Pass parameters as structured fields, not as one JSON string.** Handing a whole
  payload to a raw or unparsed input slot fails with `could not be parsed as JSON`, which
  reads like a size problem and is not one.
- **Notion stores tables as `<table><tr><td>` HTML, not Markdown pipes.** A patch whose
  `old_str` is in pipe form never matches, with no error and no change. Match on the
  **cell text alone**, or replace the whole table. When replacing a page's entire content,
  include the savepoint database's block tag or the database is dropped.
- **Write one section per call.** All five in one payload can exceed what the write action
  parses.
- **Table cells take rich text only.** Write code as `` `backticks` ``; `<code>` is escaped
  and shows up as literal tag text.

For the two-column tables, set widths so the symptom column does not squeeze the remedy:

```
<table fit-page-width="true" header-row="true">
<colgroup>
<col width="330">
<col width="430">
</colgroup>
```

## Step 7 — Report

One line: the session row URL and the savepoint count.

Add a second line **only** when something did not go the way this skill describes — a role
had no matching property, a view action was missing, a write had to be retried. Name the
deviation and its consequence, nothing else. Silence here is what turned one wrong tool
call into "this MCP cannot create databases" for a whole session.

## Step 8 — Flow chart (only when asked)

When the user wants the session drawn — "flow chart", "다이어그램", "흐름도" — build it from
the savepoint rows, not from memory:

```
query  SELECT "순번", "시각", "유형", "요약" FROM "<savepoints>" ORDER BY "순번"
```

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

- Node label is `<seq> · <the label part of time>`. Detail is one click away in the row.
- Node class comes from `kind`, so blockers and decisions show at a glance.
- Default edge is `seq` order. Branch only where the conversation actually branched — a
  `blocked` node a later node resolves gets a dashed edge (`n3 -.-> n7`).
- Replace the previous chart rather than appending a second one.
- Put it under its own heading between the savepoint database and Traps.

## When to save

- Whenever the user asks, or runs `/notion-log`.
- On your own, at a natural checkpoint: a distinct piece of work finished and verified, a
  decision made, or the conversation about to turn to an unrelated topic.

Self-triggered saves stay quiet: one line, no interruption. Do not save mid-task, do not
save twice for the same stretch, never save a stretch with nothing durable in it. A
`SessionEnd` hook cannot do this — hooks run without Notion MCP access, so the save has to
happen inside the conversation.
