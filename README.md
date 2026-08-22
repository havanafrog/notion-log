<h1 align="center">notion-log</h1>

<p align="center">
  <b>Your best debugging session dies when you close the terminal.</b><br>
  This plugin files it in Notion instead — one searchable row, in one command.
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

Claude reads the session it just lived through, distills it, and writes one row:

| Task | Question | Summary | Insight | Status |
|---|---|---|---|---|
| 🔒 Migration deadlock | Why does the `orders` backfill hang in staging but not locally? | Backfill took `FOR UPDATE` on `orders` while the trigger locked `inventory` in the opposite order. Split into two transactions in `db/backfill.py:88`. Verified against a staging replica. | Lock order between the backfill and the `inventory` trigger was inverted. Postgres won't warn you — it just picks a victim. Any new backfill touching both tables must take `orders` first. | done |

Columns hold what you'd want to *search*. The page body holds the rest: the reasoning,
the commands that actually worked, the file paths, the dead ends worth remembering.

And because the session id is on the row, any log entry is one `claude --resume <id>`
away from being a live conversation again.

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
| `question` | Question · Ask · Request · 질문 · Pregunta |
| `summary` | Summary · What happened · Result · 요약 · Resumen |
| `insight` | Insight · Learning · Takeaway · 핵심 인사이트 |
| `topic` `status` `date` `source` `session` | …same idea |

Which means:

- **Already keep a worklog database?** It writes into that one. No migration, no
  second database competing with the first.
- **Not in English?** Fine. It reads your schema, matches on meaning, and writes rows
  in the language your database already uses.
- **Missing a column?** That role is skipped. It never invents property names, and it
  never alters your schema without asking first.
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

## Use

```
/notion-log
```

or just say it — "log this to Notion", "save this session", "노션에 정리해줘". The skill
triggers on intent, not on exact wording.

Covered three unrelated things in one session? It writes three rows. A mushy merged row
is a row you'll never find again.

## Config (optional)

First run finds your database and caches it in `~/.claude/notion-log.json` so later
sessions skip the search:

```json
{
  "data_source_url": "collection://f55b68c8-b7a6-4c37-8bf5-6ab754f19b96",
  "database_name": "Claude Work Log"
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
