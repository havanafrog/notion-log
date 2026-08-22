# notion-log

A [Claude Code](https://claude.com/claude-code) plugin that summarizes the current
session and files it in Notion as one database row.

It adapts to the log database you already keep — any column names, any language. If you
don't have one, it creates a sensible default.

## Roles, not column names

The skill resolves these **roles** against your live Notion schema, so `Summary`,
`요약`, `Resumen`, and `What happened` all work:

| Role | Content |
|---|---|
| title | Session topic, short noun phrase |
| question | What you actually asked |
| summary | What was actually done or concluded |
| insight | The part worth re-reading months later |
| topic | Tags, reusing your existing options |
| status | done / in progress / blocked |
| date | Session date |
| source | Repo and branch |
| session | Session id — reopen with `claude --resume <id>` |

Missing roles are skipped, never invented. The full detail — reasoning, commands, file
paths, dead ends — goes in the page body.

## Install

```
/plugin marketplace add havanafrog/notion-log
/plugin install notion-log@notion-log
```

Requires a Notion MCP server connected (`/mcp`).

## Use

```
/notion-log
```

Or just say "log this session to Notion" / "노션에 정리해줘".

## Config (optional)

The skill searches for your log database on first use and remembers it in
`~/.claude/notion-log.json`. To point it at a specific database yourself:

```json
{
  "data_source_url": "collection://f55b68c8-b7a6-4c37-8bf5-6ab754f19b96",
  "database_name": "Claude Work Log"
}
```

Get the `collection://` URL by asking Claude to fetch your database in Notion.

## License

MIT
