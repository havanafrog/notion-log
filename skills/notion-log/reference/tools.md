# Notion MCP tool families

Read this before step 0.5. `SKILL.md` is written in terms of *actions*; this file maps
actions onto the tools a given server actually exposes.

There are at least two families in the wild, and they share no tool names.

**Connector-style** — the Notion-hosted MCP server, added through `/mcp` or a claude.ai
connector. Tools are named for intent and operate on data sources (`collection://<uuid>`):

```
notion-search  notion-fetch  notion-create-pages  notion-update-page
notion-create-database  notion-update-data-source  notion-update-view
notion-query-data-sources  notion-get-users
```

**Raw-API-style** — a server wrapping the public Notion REST API, usually run over stdio
with a personal access token (`ntn_…`). Tools are named after the endpoints:

```
API-post-search  API-retrieve-a-page  API-get-block-children  API-post-page
API-patch-page  API-update-page-markdown  API-patch-block-children
API-post-database-query  API-update-a-database  API-get-self
```

The prefix (`mcp__notion__`, `mcp__notion-personal__`, anything else) is chosen by the
user when they add the server. **Do not pattern-match on it to decide whether Notion is
available.** List the tools you actually have and match on what they do.

## Action map

| Action | Connector-style | Raw-API-style |
|---|---|---|
| identity + capabilities | `notion-fetch` with id `self` | `API-get-self` |
| search | `notion-search` | `API-post-search` |
| read a page | `notion-fetch` | `API-retrieve-a-page` + `API-get-block-children` |
| read a database schema | `notion-fetch` on `collection://…` | `API-retrieve-a-database` |
| create a row | `notion-create-pages` | `API-post-page` with `parent.database_id` |
| update row properties | `notion-update-page` | `API-patch-page` |
| edit a page body | `notion-update-page` + `update_content` | `API-update-page-markdown`, or `API-patch-block-children` to append |
| create a database | `notion-create-database` | usually **absent** — see below |
| make a database inline | `notion-update-data-source` `is_inline: true` | `API-update-a-database` `is_inline` |
| set view columns + sort | `notion-update-view` | **absent** — views are not in the public API |
| query rows | `notion-query-data-sources` (SQL) | `API-post-database-query` (filter/sort JSON) |

Anything not in this table is not needed by this skill.

## Capabilities, before you need them

Connector-style servers return a `current_tool_access` map alongside the identity result:

```json
"create_database":     { "status": "available" },
"query_data_sources":  { "status": "available_with_limit", "upgrade_url": "…" },
"query_meeting_notes": { "status": "upgrade_required" }
```

Step 0.5 already makes that call, so read the map there instead of learning about a
missing capability from a 400 several steps later.

`available_with_limit` is a plan quota, not a permission — the call works until the quota
is spent. On such a plan, budget one `query` per save for the `seq` lookup, and a second
only when a flow chart is actually asked for.

## Missing capabilities

**No create-database action.** The public API's create-a-data-source endpoint rejects new
databases:

```
400 Creating new databases with data sources is not supported in this endpoint
for API version 2025-09-03 and later. Use the Create Database API instead.
```

This error alone is **not** proof the server cannot create databases — on a
connector-style server it means only that the wrong tool was picked. Check the full tool
list, and the capability map above, first.

If there genuinely is no create-database action, stop and tell the user. The savepoint log
is a database by design: a table pasted into the page body cannot be sorted, cannot be
queried for the next `seq`, and cannot be read back by the flow chart. Reporting the
missing capability beats writing half a log the next session cannot extend.

**No view action.** Skip the column-order and sort configuration. Rows are still correct;
the columns come out in the API's own order and the user can drag them. Do not compensate
by renaming properties to force an alphabetical order.

**No SQL query.** `API-post-database-query` returns rows as JSON with a `sorts` array.
Sort by `seq` descending and read the highest value off the first row.

## Two servers connected at once

Both families can be connected simultaneously — commonly a work account through a
connector and a personal account through a token. They are separate workspaces with
separate contents, and neither tool name hints at which is which.

Resolve it by identity, never by name: call the identity action on each and show the user
the workspace name and account email. That is step 0.5, and it is why step 0.5 exists.
