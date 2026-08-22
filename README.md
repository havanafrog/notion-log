# notion-log

A [Claude Code](https://claude.com/claude-code) plugin that summarizes the current
conversation and files it in a Notion database as one row.

| Column | Content |
|---|---|
| `제목` | Topic, short noun phrase |
| `질문` | What the user actually asked |
| `답변 요약` | What was actually done or concluded |
| `핵심 인사이트` | The part worth re-reading months later |
| `태그` | 코드 / 설정 / 리서치 / 디버깅 / 문서 / 기획 |
| `상태` | 완료 / 진행중 / 막힘 |
| `날짜` | Session date |
| `출처` | Repo and branch |
| `세션` | Session ID — reopen with `claude --resume <id>` |

Full detail — reasoning, commands, file paths, dead ends — goes in the page body.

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

Or just say "노션에 정리해줘" / "log this to Notion".

The database **Claude 대화 로그** is created automatically on first use and reused
after that.

## License

MIT
