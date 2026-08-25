# Notion MCP tool families

Read this before step 0.5. Everything in `SKILL.md` is written in terms of *actions*;
this file maps actions onto the tools a given server actually exposes.

There are at least two families in the wild, and they share no tool names.

**Connector-style** — the Notion-hosted MCP server, added through `/mcp` or a
claude.ai connector. Tools are named for intent and operate on data sources
(`collection://<uuid>`):

```
notion-search  notion-fetch  notion-create-pages  notion-update-page
notion-create-database  notion-update-data-source  notion-update-view
notion-query-data-sources  notion-get-users
```

**Raw-API-style** — a server that wraps the public Notion REST API, usually run over
stdio with a personal access token (`ntn_…`). Tools are named after the endpoints:

```
API-post-search  API-retrieve-a-page  API-get-block-children  API-post-page
API-patch-page  API-update-page-markdown  API-patch-block-children
API-post-database-query  API-update-a-database  API-get-self
```

The prefix (`mcp__notion__`, `mcp__notion-personal__`, something else entirely) is set
by the user when they add the server. **Do not pattern-match on it to decide whether
Notion is available.** List the tools you actually have and match on what they do.

## Action map

| Action | Connector-style | Raw-API-style |
|---|---|---|
| identify workspace + account | `notion-fetch` with id `self` | `API-get-self` |
| search | `notion-search` | `API-post-search` |
| read a page | `notion-fetch` | `API-retrieve-a-page` + `API-get-block-children` |
| read a database schema | `notion-fetch` on `collection://…` | `API-retrieve-a-database` |
| create a row | `notion-create-pages` | `API-post-page` with `parent.database_id` |
| update row properties | `notion-update-page` | `API-patch-page` |
| edit a page body | `notion-update-page` + `update_content` | `API-update-page-markdown`, or `API-patch-block-children` to append |
| create a database | `notion-create-database` | **usually absent** — see below |
| make a database inline | `notion-update-data-source` `is_inline: true` | `API-update-a-database` `is_inline` |
| set view columns + sort | `notion-update-view` | **absent** — views are not in the public API |
| query rows | `notion-query-data-sources` (SQL) | `API-post-database-query` (filter/sort JSON) |

Anything not in this table is not needed by this skill.

## Missing capabilities and what to do

**No create-database tool.** The public API's create-a-data-source endpoint rejects new
databases:

```
400 Creating new databases with data sources is not supported in this endpoint
for API version 2025-09-03 and later. Use the Create Database API instead.
```

If no tool corresponds to that Create Database API, the savepoint log cannot be a
database on this server. Use the degraded table mode in step 4 and say so in step 7.

Getting this error is **not** by itself proof the server cannot create databases — on a
connector-style server it only means the wrong tool was picked. Check the full tool list
first.

**No view tool.** Skip the column-order and sort configuration. Rows are still correct;
the columns just come out in the API's own order, and the user can drag them. Do not
compensate by renaming properties to force an alphabetical order.

**No SQL query.** `API-post-database-query` returns rows as JSON with a `sorts` array.
Sort by the `seq` property ascending; read the highest `seq` from the last row rather
than with an aggregate.

## Two servers connected at once

Both families can be connected simultaneously — commonly a work account through a
connector and a personal account through a token. They are separate workspaces with
separate contents, and neither one's tool name hints at which is which.

Resolve it by identity, never by name: call the identity tool on each and show the user
the workspace name and account email. This is step 0.5, and it is the reason step 0.5
exists.
