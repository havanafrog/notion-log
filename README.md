# notion-log

A [Claude Code](https://claude.com/claude-code) skill that summarizes the current
conversation and files it in a Notion database as one row.

Each session becomes a row with three columns:

| Column | Content |
|---|---|
| 질문 | What the user actually asked |
| 답변 요약 | What was actually done or concluded |
| 핵심 인사이트 | The part worth re-reading months later |

Plus `제목`, `날짜`, and `출처` for retrieval. The full detail — reasoning, commands,
file paths, dead ends — goes in the page body.

## Install

```bash
git clone https://github.com/havanafrog/notion-log.git ~/.claude/skills/notion-log
```

Restart Claude Code. Requires a Notion MCP server connected (`/mcp`).

## Use

Say "노션에 정리해줘" (or "log this to Notion") at the end of a session.

The database **Claude 대화 로그** is created automatically on first use and reused
after that.

## License

MIT
