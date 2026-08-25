<h1 align="center">notion-log</h1>

<p align="center">
  <b>Your best debugging session dies when you close the terminal.</b><br>
  This plugin files it in Notion instead — one row per session, one savepoint per checkpoint.
</p>

<p align="center">
  <a href="#install"><img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude%20Code-plugin-D97757"></a>
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-black"></a>
  <img alt="zero dependencies" src="https://img.shields.io/badge/dependencies-0-brightgreen">
</p>

---

## The problem

You spent two hours finding out *why* the migration deadlocks. You fixed it. You closed
the tab.

Three months later you hit it again — and the only trace is a commit message that says
`fix: deadlock`.

Scrollback isn't memory. `--resume` only helps if you remember which of your 400
sessions to resume.

## What it does

```
> /notion-log
```

Claude reads the session it just lived through, distills it, and files it in two levels:

```
Claude Work Log                       (your database — metadata only)
└ 🔒 Migration deadlock               ← one session = one row
    Task · Date · Status · Topic      ← the only columns it writes
    └ ▾ Savepoints                    (a database inside that row — the real log)
       ┌───┬──────────────────┬─────────┬──────────────────┬────────────────────┐
       │ # │ When             │ Kind    │ Question         │ Answer             │
       ├───┼──────────────────┼─────────┼──────────────────┼────────────────────┤
       │ 1 │ 2026-08-24 14:05 │ blocked │ Why does the     │ Backfill took FOR  │
       │   │                  │         │ backfill hang in │ UPDATE on orders   │
       │   │                  │         │ staging only?    │ while the trigger… │
       │ 2 │ 2026-08-24 16:20 │ solved  │ Safe to ship?    │ Split into two     │
       │   │                  │         │                  │ transactions in    │
       │   │                  │         │                  │ db/backfill.py:88  │
       └───┴──────────────────┴─────────┴──────────────────┴────────────────────┘
```

Run it again an hour later and it appends a savepoint — it does not open a second row.

The parent database stays an **index**: date, status, topic, nothing else. No wall of
summary text stretching your table sideways. The log itself lives one level down, where
a log belongs, and each savepoint's page body holds the rest — the reasoning, the
commands that actually worked, the file paths, the dead ends worth remembering.

The session id sits in the first line of the row's page, so any log entry is one
`claude --resume <id>` away from being a live conversation again.

## Ask it to draw the session

Every savepoint is stamped with a timestamp, a position, and a kind — *ask, work,
decide, blocked, solved*. Which means the log is a graph, not just a list:

```
> draw this session as a flow chart
```

```mermaid
flowchart TD
  n1["1 · Backfill hangs in staging"]:::blocked --> n2["2 · Trace the lock order"]:::work
  n2 --> n3["3 · Split into two transactions"]:::decide
  n3 --> n4["4 · Verified on a replica"]:::solved
  classDef work fill:#f3f4f6,stroke:#9ca3af
  classDef decide fill:#ede9fe,stroke:#8b5cf6
  classDef blocked fill:#fee2e2,stroke:#ef4444
  classDef solved fill:#dcfce7,stroke:#22c55e
```

It writes the Mermaid straight into the session page, where Notion renders it. Blockers
come out red, decisions purple — you can see where the two hours actually went.

## Why not just a template?

Because a template makes *you* do the summarizing, and you won't.

The whole point is that the model already has the full session in context — the false
starts you dropped, the error you pasted at 2am, the reason you rejected the first fix.
It writes the row while it still knows all of that. You type nine characters.

## It adapts to *your* database

Most Notion plugins hardcode their column names and break the moment your database
isn't in English or doesn't match their schema.

This one defines **roles**, then resolves them against your live schema by meaning:

| Role | Matches |
|---|---|
| `title` | Task · Name · Title · 과제 · Tarea · Aufgabe |
| `date` | Date · Day · 날짜 · Fecha · Datum |
| `status` | Status · State · 상태 · Estado |
| `topic` | Topic · Tags · Labels · 주제 · Etiquetas |
| savepoint `time` `question` `answer` `summary` | …same idea, one level down |

Which means:

- **Already keep a worklog database?** It writes into that one. No migration, no
  second database competing with the first.
- **Not in English?** Fine. It reads your schema, matches on meaning, and writes rows
  in the language your database already uses.
- **Missing a column?** That role is skipped. It never invents property names, and it
  never alters your schema without asking first.
- **Extra columns you use for something else?** Untouched. It only ever writes the four
  metadata roles.
- **Starting from zero?** It creates a sensible database on first run.

## Install

```
/plugin marketplace add havanafrog/notion-log
/plugin install notion-log@notion-log
```

Then connect Notion if you haven't:

```
/mcp
```

That's it. No API keys to paste, no integration to configure in Notion's settings — it
rides on the Notion MCP server you already authorized.

### It checks which workspace it is about to write to

Plenty of people have two Notion accounts connected at once — a work one and a personal
one. A session log is whatever the session was about, and a job hunt filed into the
employer's workspace is not fixed by deleting the page.

So before the first write it prints the workspace and account it resolved, and if that
account is not a personal one it stops and asks. Two servers connected? It shows both and
lets you pick, rather than taking whichever answered first.

### It works on both kinds of Notion MCP server

The hosted connector and a token-based server wrapping the REST API expose completely
different tool names. The skill is written in terms of actions and maps them onto
whatever is actually connected. Where the token-based server cannot create a database at
all, the savepoint log degrades to a fixed-header table in the page and says so, instead
of failing halfway through.

## Use

```
/notion-log
```

or just say it — "log this to Notion", "save this session", "노션에 정리해줘". The skill
triggers on intent, not on exact wording.

Claude also saves on its own at natural checkpoints — a piece of work finished, a
decision made, the conversation about to change subject. Quietly: one line, no
interruption.

## Config (optional)

First run finds your database and caches it in `~/.claude/notion-log.json` so later
sessions skip the search:

```json
{
  "data_source_url": "collection://f55b68c8-b7a6-4c37-8bf5-6ab754f19b96",
  "database_name": "Claude Work Log",
  "sessions": {
    "<session-id>": {
      "page_id": "<session row>",
      "savepoint_mode": "database",
      "savepoints_data_source": "collection://..."
    }
  }
}
```

Point it somewhere else by editing that file. Ask Claude to fetch the database in Notion
if you need its `collection://` URL.

## Requirements

- Claude Code
- A Notion MCP server connected via `/mcp`

## What it deliberately doesn't do

- **No SessionEnd hook.** Background hooks don't get the Notion MCP connection, so an
  "automatic" version would fail silently. An explicit `/notion-log` that works beats a
  hook that doesn't.
- **No local database, no sync daemon, no vector store.** Notion is the store. This is
  one skill file.
- **No transcript dumping.** A wall of raw conversation isn't a knowledge base. The
  point is the distillation.

## License

MIT
