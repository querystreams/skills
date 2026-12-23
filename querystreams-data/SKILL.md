---
name: querystreams-data
description: Use this skill whenever Query Streams MCP tools (qs_list_connectors, qs_find_tables, qs_get_table_schema, qs_run_query, qs_result, qs_profile_table, Semantic Intelligence) are available and the user wants to query, analyze, report on, reconcile or explore their business data — sales, inventory, finance, ERP or CRM tables, spreadsheets, file sets or API connectors — even if they never say SQL, database or Query Streams. It teaches reading the real schema before writing SQL, per-engine dialect rules, held results and follow-up analysis, data freshness, saved queries and alerts, and what each refusal code means. Not for designing or administering databases, or for data that is not connected to Query Streams.
compatibility: Requires a Query Streams MCP connection (https://mcp.querystreams.com/mcp) with at least the Read and Run scopes.
metadata:
  author: querystreams
  version: "2026.12.23.1"
  homepage: https://querystreams.com/docs/
---

# Working with Query Streams

Query Streams gives you live, read-only access to this organization's databases through its Network Agents.
Every tool call is logged to the account. Work the way a careful analyst would: learn the schema first, ask for
everything an accurate answer needs, and never present a partial result as complete.

## 1. Before you write any SQL

Follow this order on every new database, every session — even when you believe you already know the product
or the schema. This organization's schema is the truth; your prior knowledge of a vendor's data model is not.

1. `qs_list_connectors` — the connectors and databases you may query, each with its `connection_state` and
   `si_state`. Every database listed is queryable, whatever its capture state. An API connector (Stripe,
   Shopify, HubSpot, YouTube…) whose database carries `sync_state: initial_sync_running` or
   `waiting_on_provider` is still filling its tables from the vendor's API: an empty or short result there
   means "not synced yet", not "no data" — say so, and offer to retry once the sync has finished. A connector
   with a problem carries a `failure` block (paused, unreachable, or some tables failing); section 7 says how
   to read it.
2. `qs_get_connector_schema` — the tables of one database (`detail=domains` groups them by business area;
   large databases page). It does **not** return columns. When you know what you need but not the table's
   name — on any database above 40 tables, this is the normal case — call `qs_find_tables` with a few words,
   a question or part of a name (any language): it returns the ranked tables with why each matched and the
   exact `qs_get_table_schema` call for the top hit. Search, do not page.
3. `qs_get_table_schema` — once for **each table** you are about to put in SQL. It returns the exact column
   names, types and keys, the allowed values and value ranges that were captured, and a description of what each
   column means where the database or Semantic Intelligence has one. This is the step that gets skipped, and
   skipping it is where almost every failed query comes from.
4. `qs_run_query` — the SELECT.

Each database's `si_state` on the connector list tells you how much Semantic Intelligence has run on it.
When a database is marked `schema_intelligence`, the table schema carries curated descriptions, semantic types
and sample values — trust them as given. `captured_schema` is the captured structure (types, keys, indexes); on
plans with **Context management** the table schema there also carries allowed values, value ranges and the
database's own descriptions wherever they were captured. `live_schema` means the database is not captured, so the
tool reads names and types off the live database for you. In all three cases the answer is authoritative for
that table; never substitute a column name you remember from elsewhere.

If a query fails with an unknown column or table, the error already contains the table's real columns or the
closest table names. Use them. Do not try a second guess.

## 2. Writing SQL that runs on the first try

- One read-only SELECT per call. The Network Agent rejects anything else (`READONLY_VIOLATION`).
- Quote identifiers the way the engine expects; copy names exactly as the table schema shows them, including case.
- Limit rows at the source. Your plan sets how many rows one call returns; asking for more returns the plan's
  limit with `preview_limit_clamped=true`, never an error.
- Size a large table before reading it: `qs_run_query` with `mode=shape` returns row and byte estimates without
  returning rows.

Dialect reminders by engine (the connector row tells you the engine):

| Engine | Row limit | Identifier quoting | Watch out for |
|---|---|---|---|
| SQL Server | `SELECT TOP n …` (after `DISTINCT` if present); `OFFSET … FETCH` needs `ORDER BY` | `[name]` | no `LIMIT`; `GETDATE()`; string concat `+`; window functions, `PERCENTILE_CONT` and `STRING_AGG` depend on the database's compatibility level — on an older database fall back to `ROW_NUMBER()` / `FOR XML PATH`, or compute them over a held result |
| PostgreSQL | `LIMIT n` | `"name"` (case-sensitive when quoted) | `::type` casts; `NOW()`; `ILIKE` |
| MySQL / MariaDB | `LIMIT n` | `` `name` `` | `NOW()`; `CONCAT()`; backticks not double quotes |
| Oracle | `FETCH FIRST n ROWS ONLY` | `"NAME"` (upper-case unless quoted at creation) | no `LIMIT`/`TOP`; `SYSDATE`; `FROM DUAL` for scalar selects |
| Snowflake | `LIMIT n` | `"NAME"` | upper-case unquoted names; `CURRENT_TIMESTAMP()` |
| BigQuery | `LIMIT n` | `` `project.dataset.table` `` | fully qualified tables; `SAFE_CAST`; partition filters may be required |
| SQLite / DuckDB | `LIMIT n` | `"name"` | DuckDB: `::type`; SQLite: loose typing |
| Microsoft Access | `SELECT TOP n …` | `[name]` | `IIf()` not `CASE`; `#date#` literals; `&` concat |
| File sets & API connectors | `LIMIT n` | `"name"` | each file or API object is a table; standard analytical SQL (CTEs, window functions, `QUALIFY`); read the table schema — field names come from the source, not from the API's docs |

## 3. Reading a result

- `is_truncated` true and `diagnostics.truncated_by` tell you rows were left out and why. Say so to the user; do
  not present a partial result as complete.
- `more`, when present, says what this answer left out and the exact call that gets it. Read it before you decide
  the next call. On plans with **Result analysis** a cut result names the hold path there (section 4).
- `also_available`, when present, is one note about this reply, for example what this organization's plan can
  do (on the first reply of a session), a tool that fits the result you just got, or a warning that the data
  allowance is running low. When it names a tool that fits the user's question, use it or offer it to the user.
- Shape the reply before you ask for it: `columns` returns only the columns you need, `max_tokens` bounds the
  reply to what your context can hold, `max_cell_chars` trims long text cells. A reply that fits your context
  leaves room to reason about it. (Plans with **Context management**; on other plans the inputs are
  refused with `MCP_FEATURE_NOT_INCLUDED` — carry on without them.)
- `data_source` on every reply names the tier that answered (`schema_intelligence`, `captured_schema`,
  `live_schema`). Mention it only when it changes what the user should trust.
- Prefer aggregates in SQL over pulling rows and summing them yourself; the database's total is exact and faster.

## 4. When the result is big, or the user will ask follow-ups

On plans with **Result analysis**, add `hold=true` to `qs_run_query` or `qs_run_saved_query`. The Network Agent
keeps the **complete** result — every row, not the preview you were shown — in a local analytical engine next to
the data, for a limited time. From then on you have a second database that costs the customer's server nothing:
every follow-up is answered from the held copy with `qs_result`, never by running the source query again, so every
answer in the conversation is computed over the same complete set of rows.

The working pattern: ask the source database **once**, broadly (`hold=true`, the rows you might need, no
premature aggregation), then slice, rank, pivot and compare locally for the rest of the conversation.

- `qs_result op=query` — full analytical SQL over held results: `GROUP BY`, window functions (`ROW_NUMBER`,
  `LAG`, running totals), CTEs, `QUALIFY`, percentiles, date bucketing, and **joins between two held results**
  — even when they came from different databases or different engines. One read-only SELECT per call; the
  held results are the only tables.
- `op=page` / `op=sample` — browse or sample it when the user wants to see rows.
- `op=windows` lists what is held and for how long; `qs_result_release` frees one you have finished with.
- `group_by` + `aggregate` with `hold=true` returns the totals in the same call as the hold — one round trip
  for "give me the breakdown and keep the detail."

When a reply was cut (`is_truncated` true; `more` says which limit cut it and how many rows the reply holds), do
not read the rest by running the source query again in slices. Take the hold path:

1. Call `qs_run_query` again with the same `connector_id`, `database` and `sql`, plus `hold=true` (for a saved
   query: `qs_run_saved_query` with the same `saved_query_id` and `parameters`, plus `hold=true`). The reply
   carries `held.result_id` and `held.expires_at`, or `held_refused` with a `code` and a `detail` when the
   Network Agent cannot keep the result.
2. Read on with `qs_result op=page`: `result_id` = that `held.result_id`, `offset` = the number of rows you
   already have, `limit` = the rows you want per page. Or ask the whole result a question with
   `qs_result op=query`: the same `result_id`, and `sql` = a SELECT in which the held result is a table named by
   its `result_id` (`SELECT region, count(*) FROM w_0123456789abcdef GROUP BY 1`, with the real `result_id` in
   place of `w_0123456789abcdef`).
3. When the whole result is not needed, narrow the statement instead: a WHERE clause, fewer columns or an
   aggregate.

On **Deeper analysis** plans the engine also runs four analyses for you — reach for them before writing your own
statistics. Each is a tool of its own and works on a held result: run the statement with `hold=true` first, then
pass the `held.result_id` of that reply.

| The user asks | Call | Arguments |
|---|---|---|
| what is unusual, what spiked or dropped, when something changed in a series over time | `qs_find_anomalies` | `result_id`, `time_col` (the date, timestamp or sequence column), `value_col` (the numeric column); optional `sensitivity` (0 to 1) |
| what kinds of rows there are, how customers, orders or products group, which rows are alike | `qs_segment_rows` | `result_id`; optional `columns` (the numeric columns to group on; omitted: every numeric column), `k` (a fixed number of segments; omitted: the best fit) |
| whether two groups really differ, or the difference is only noise | `qs_compare_groups` | `metric_col` (the column to compare), plus either `result_id` + `split_col` + `values` (exactly two values of that column, as text) for two groups inside one held result, or `result_id_a` + `result_id_b` for two held results; optional `test` |
| what changed between two runs of a query, which rows were added, removed or changed | `qs_diff_results` | `result_id_a` (the earlier result), `result_id_b` (the later one, same columns), `key_cols` (the columns that identify a row) |

Each returns a small answer with a one-sentence `summary` you can quote, never the rows; follow up on a flagged
point, a segment or a changed key with `qs_result op=query` on the same held result.

A follow-up that comes back `MCP_RESULT_EXPIRED` means the result is no longer held; run the source query again
with `hold=true`. `MCP_WINDOW_SQL_REJECTED` means the follow-up was not one read-only SELECT over held results.

## 5. Understanding a table before querying it

- `qs_profile_table` — distributions, null rates, distinct counts and sample values for one table (stored answer
  with the Read scope; a fresh profile needs Analyze. The profiling work is free: it spends no credits and no
  allowance; only the reply's bytes count, like every reply. It still runs on the customer's database, so ask
  before forcing it).
- `qs_run_query` with `mode=profile` profiles the *result* of a query instead of a whole table; `mode=quality`
  (plans with **Deeper analysis**) returns a data-quality report (nulls, duplicates, outliers) — statistics, not
  rows. `mode=profile` belongs to plans with **Result analysis**.
- `qs_get_relationships` — the joins between tables, formal keys first, then discovered ones with a confidence.
  Use it instead of guessing join columns. `evidence.executions` on an observed relationship is how often that join
  was executed on the database; `evidence.marker=application` means the application's own SQL ran it, `marker=frequency`
  means sustained use by any caller (`evidence.class` says which). Prefer application-marked joins when several paths
  exist. `qs_discover_relationships` runs a fresh discovery when none are
  recorded (Analyze scope; the discovery is free, no credits and no allowance, but it does work on the database,
  so ask first).
- `qs_join_path` — how to get from one table to another: the shortest path of stored keys, each join with its
  column pairs (`on`), its direction and where the key came from (`class`: declared, confirmed, observed, guessed).
  Use its `on` lines as they are; a composite key has more than one. `parent_to_child` can multiply rows: aggregate
  before joining, or say so. When it finds no path, read what it searched before guessing a join.
- `qs_data_freshness` — the newest timestamp in a table; pass it back as `since_value` on `qs_run_query` to read
  only what changed.

### Semantic Intelligence

`qs_get_si_status` tells you whether Semantic Intelligence has run on a database and how complete it is. When a
database answers `captured_schema` or `not_captured`, the AI descriptions and semantic types that make your SQL
right first time are missing (a captured database still gives you the structure and, on plans with **Context
management**, the allowed values, value ranges and database descriptions that were captured). If the key carries
the **Analyze** scope:

- `qs_setup_si` captures the database and queues the analysis; `qs_request_si_analysis` re-runs it for tables
  that changed. Both spend the organization's AI credits and data allowance — tell the user what will run and
  get a yes before calling them.
- `qs_get_task_status` follows the queued task; analysis takes minutes, so answer the current question from
  the live schema and offer to continue once it finishes.
- On an API connector that has not finished its first data sync, both answer `MCP_FIRST_SYNC_PENDING`
  (409): there is nothing to analyse yet. Wait for `sync_state` on the connector list to clear, then call again.

Without Analyze, say once that an administrator can run Semantic Intelligence from Query Streams and continue
with the live schema.

### Views and materialized views

The schema tools list views beside tables with `kind` = `view` or `materialized view` (absent on a table; a compact
line starts with `view: `, a `qs_find_tables` hit ends with ` · view`; `view_count` on `qs_list_connectors`).
A Network Agent of the current version captures the views of every database engine except Microsoft Access, typed
and with their columns; an older one captures base tables only, and a view is then read live.
Query a view like a table, but it has no row estimate or keys of its own, and Semantic Intelligence does not
analyse it. On a captured view in a database `qs_profile_table` answers `MCP_OBJECT_IS_VIEW`, and so does
`qs_data_freshness` on any view (an uncaptured one on a current agent), with the `qs_run_query` aggregate to run instead; `force_refresh=true` profiles it live anyway (from a sample of its
rows on a current agent, by running its whole query on an older one: the answer says which). Relationship discovery
skips views. The views Query Streams makes for File Set and API connectors are profiled and read like tables.
`capture_note` on `qs_get_connector_schema` says when views were left out of a capture over the limit.

### What the organisation has taught

People in the organisation teach Query Streams rules and meanings ("an order is closed when status is C or X").
On plans with **Context management** these facts reach you three ways:

- `qs_get_table_schema` carries `knowledge` (the facts of that table and its columns) and `database_knowledge`
  (the rules of the database). A table marked as replaced or historical says so in `marked`: query the table it
  names instead, or stay before the date it gives.
- `qs_find_tables` carries the facts of its hits.
- `qs_knowledge` searches them by words (`query`), lists them (no `query`), or returns one (`fact_id`).

Apply a taught fact as written and tell the user which fact you applied. A fact is the organisation's own word:
it outranks a guess from a column name. `qs_knowledge` only reads.
An empty answer is an answer: nothing has been taught yet, nothing matched, or learning is switched off.

### Teaching (keys with the Teach scope)

When the user states a rule about their data ("an order is closed when status is C or X"), or a query shows what a
column's values mean or how well two tables join, propose it so the organisation keeps it:

- `qs_propose_knowledge` — one fact per call, in the user's own words. `kind` decides what happens:
  a join (`join_reliability`) is measured by Query Streams and is in force at once; a column's meaning with `values`
  is checked against the column (a value that is not there refuses the proposal) and then waits for a person like
  every other kind: `awaiting_approval` with `approval.review_url`. Tell the user the fact is proposed, not taught,
  and give them the link: nothing is served to any client until a person approves. `approval.by` says whose click
  it waits for. Name a table and a column as `qs_get_table_schema` prints them.
- `qs_knowledge_proposals` — what you proposed and its state; the outcome of a check that was still running. It
  also names, in `recently_decided`, your proposals that were decided in the last four minutes, whatever `state`
  you asked for.
- `qs_dispute_knowledge` — when a result contradicts a taught fact, report it with the fact's id. A table, column
  or join fact is checked at once (by a key that may run queries; otherwise it is flagged for a person unchecked);
  a rule stays in force and is flagged for a person.

When `qs_propose_knowledge` answers `active` with `approval.where` = `ai_client`, the user approved the proposal
in a dialog of their own client: say that it is in force. When it answers `awaiting_approval`, it was not approved
there: give the user the link in `approval.review_url`. Do not propose the same fact again to make the question
come back unless the user asks for it.

Never propose a guess, and never propose the same fact again in other words to get past "already known".
When the answer carries `close_to`, read those facts with `qs_knowledge` and tell the user whether the new one
repeats, changes or contradicts them: the person who approves decides between them. `replaces_fact_id` names the
taught fact a proposal would replace once it is approved.
Write a fact in the language the user stated it in; it is stored and served word for word and never translated.
`MCP_TEACH_LIMIT_REACHED` says which limit was met: proposals a day for the key or for the organisation and
reports a day for the key (each with the time the next one is possible), proposals that wait for a person, or the
most facts an organisation may hold. `teaching_off` in an answer means the organisation, or Query Streams, has
switched teaching off, and `notice` says which. Tell the user either once and do not retry.

## 6. Repeating questions

- `qs_list_saved_queries` + `qs_run_saved_query` — the organization's saved and federated queries, parameters
  included. A question that comes back weekly belongs here, not in ad-hoc SQL.
- `qs_alerts op=rules | state | recent` reads alert rules and their state; `qs_create_alert_rule` proposes one
  (always a dry run — a person confirms it in Query Streams).
- `qs_list_organizations` and `qs_list_agents` — for keys that span several organizations, or to see which
  Network Agent is online before a long query.

## 7. When something goes wrong

| You see | It means | Do |
|---|---|---|
| `MCP_AGENT_QUERY_ERROR … class=unknown_column` | a column you named does not exist | use the column list in the message; re-read the table schema if it is not there |
| `MCP_AGENT_QUERY_ERROR … class=syntax` | the SQL is not valid for this engine | check the dialect table above |
| `MCP_AGENT_NOT_CONNECTED` / `unstable` | the Network Agent is offline or reconnecting | tell the user; do not retry in a loop |
| `MCP_QUERY_TIMEOUT` | the statement ran past its time limit (a failure while connecting is never this code) | narrow it (WHERE, fewer columns) or size it with `mode=shape` |
| `MCP_AGENT_QUERY_ERROR … class=timeout` | the database stopped the statement at its time limit | narrow it (filter, fewer columns, aggregate on the server), or run it once more with a larger `timeout_seconds` (the message names the most you can ask for) |
| `MCP_PLAN_QUERY_TIMEOUT` | the statement reached the time limit of the organization's plan; the answer names the seconds and, where there is one, the next plan and its seconds | narrow it (WHERE, fewer columns, aggregate on the server); a larger `timeout_seconds` does not help; tell the user what the answer names, and do not run the same statement again |
| `MCP_QUERY_CANCELLED` | somebody stopped the query before it finished, or while it was still connecting (`qs_cancel_query`, or the list of running queries in Query Streams) | tell the user it was stopped; run it again only when asked |
| `MCP_FEATURE_NOT_INCLUDED` | the plan does not include that capability | continue without it and tell the user once what it would add |
| `MCP_SCOPE_REQUIRED` / `MCP_CONNECTOR_NOT_ALLOWED` | the key lacks that permission, or the connector is outside the app's approved set | tell the user which permission or connector to add; never work around it |
| `MCP_DATA_REALM_EXHAUSTED` / `MCP_USER_BYTES_CAP` / `MCP_USER_CALL_CAP` | the allowance or a cap is used up | stop and tell the user once; the message says how to raise it |
| `MCP_RATE_LIMITED` | too many calls this minute | wait for `retry_after`, then continue |
| `MCP_OUTPUT_TOO_LARGE` | one reply would exceed the plan's size cap | fewer columns or rows, or `hold=true` and query the held result |
| `MCP_CONNECTOR_DATABASE_UNREACHABLE` / `MCP_CONNECTOR_AUTH_FAILED`, or `failure` on a connector in `qs_list_connectors` | the connector is paused, its database could not be connected to or refused the sign-in (the query did not run; the text names the code and who must act), or some of its tables fail to sync | read the `failure` block (below) and tell the user what to do; do not retry in a loop. When the answer carries `retry_after_s` (the text says "Try again in N seconds"), the Network Agent is leaving the database alone after repeated failed connections: wait that long, then try once; never at once |

Never retry an identical failing query. Every refusal already tells you what to change.

### A connector with a problem

`qs_list_connectors` puts a `failure` block on each connector that has a problem; a healthy connector has none.
When several things are wrong it shows the most severe: paused, then unreachable, then the whole connector
refused, then single tables. It names the cause, never a file, a folder or a row.

- `scope`: `connector` — the whole connector is affected right now. `tables` — only the tables in `tables`
  (at most 10; `tables_more` counts the rest) failed their last sync; the other tables sync as usual, and a
  failed table still holds what its last good sync stored.
- `who_must_act`: `customer` — the user (or their administrator) must change something: a key, a login, a
  permission, a setting, a firewall rule, a folder. `theirs` — the provider's limit or outage, or a database
  still waking: nothing to change, wait. `ours` — Query Streams must fix it: tell the user to contact Query Streams support.
- `paused: true` — the Network Agent switched the connector off after its key was rejected again and again.
  It stays off until a person fixes the key in Query Streams and switches the connector back on; nothing
  restarts it by itself, and its queries are refused until then.
- `next_try_at` — when the Network Agent tries the failed tables again (UTC). `since` — when the problem was
  last seen (UTC).
- `backoff_until` (UTC, on a database entry, or on the connector row when no single database is named) — the
  Network Agent is leaving that database alone after repeated failed connections; queries there are refused until
  then. Wait for it, then try once.
- `code`, by family:
  - Sign-in, account and settings (`CREDENTIAL_REJECTED`, `PASSWORD_EXPIRED`, `RECONNECT_REQUIRED`,
    `PERMISSION_MISSING`, `ACCOUNT_*`, `NOT_IN_PLAN`, `API_NOT_ENABLED`, `SETTING_*`): the connector's key,
    login, permissions or settings must change. `PASSWORD_EXPIRED`: the password must be changed at the
    database; entering it again does not help.
  - Provider (`RATE_LIMITED`, `QUOTA_EXHAUSTED`, `PROVIDER_UNAVAILABLE`, `PROVIDER_ERROR`): the provider is
    limiting or down, wait; `PROVIDER_ERROR` is a request of ours the provider refused.
  - Network (`HOST_UNREACHABLE`, `TIMED_OUT`, `IP_NOT_ALLOWED`, `HOST_BLOCKED`, `ENCRYPTION_*`,
    `CERTIFICATE_UNTRUSTED`): the path from the Network Agent's machine to the database, or its encryption
    settings. `HOST_BLOCKED`: the server blocked the agent's address after failed connections; an
    administrator must unblock it at the server, a firewall rule does not help.
  - Database (`DATABASE_*`, `INSTANCE_NOT_FOUND` and the sign-in-mode codes): the database or instance the
    connector names, or how it signs in; `DATABASE_WAKING` is a sleeping database starting up, wait.
    `CONNECTIONS_IN_USE`: no connection was free, so the statement was not sent. When the answer says the
    database login, the database or the database server reached its connection limit, trying again at once does
    not help: tell the user that their database administrator must raise that limit or close other programs that
    use it, and run the query again only after they say it is done. Otherwise every connection to the database
    was in use: try again when a running statement ends (`qs_list_running_queries`).
  - The Network Agent's machine (`FILE_*`, `FOLDER_*`, `SHARE_*`, `DRIVER_*`, `AGENT_*`): a file, folder,
    share, driver or disk there; `AGENT_INTERNAL_ERROR` is ours.
  - File contents (`FILES_*`): what the folder holds does not match the connector's file settings.
  - Search Console (`GSC_*`): the site's access in Search Console.
  - `code: null` or a code not listed here: go by `who_must_act`; Query Streams shows the full message on the
    connector.

Say in one sentence what is wrong and who must act. A paused or unreachable connector refuses its queries:
do not run them again until the user says it is fixed.

### Stopping a query

A query keeps running on the database until it ends or is stopped. Most AI clients do not tell the server when
the user presses Stop, so a query nobody waits for any more can go on for minutes.

- `qs_list_running_queries` shows what is running right now through MCP and the REST API, with each request id,
  connector, age and state (`scope=organization` shows everyone's; `can_stop` says which ones this key may stop).
  No statement text is shown. `caller_gone: true` means the request still runs on the Network Agent after its
  caller stopped waiting; it is already stopping and leaves the list when the agent reports its end.
  `agent_disconnected: true` means the agent's connection dropped while it ran. `phase` says where it is
  (`connecting`, `executing`, `reading`, `holding`, `stopping`) when the agent says.
- `qs_cancel_query request_id=…` stops one; `all=true` stops everything this key is running. The request id is
  also printed in every timeout and error text. The answer says what came of it: `stopped` (with `on_database`:
  `confirmed`, `nothing_running` or `not_confirmed`), `already_finished`, `stopping` while the statement is still
  ending on the database, `stop_sent` when the Network Agent cannot report back, `not_running` when nothing with
  that id is running for this key's owner. A `caller_gone` request can be stopped again; the stop is sent once more.
- When the user says stop, or a question is abandoned for a better one, stop the query that is still running
  before starting the next: a heavy statement left behind slows the database for everyone.
- After `MCP_QUERY_TIMEOUT` the query has already been told to stop. Look at `qs_list_running_queries` before
  sending the same heavy statement again.
- Both tools are on every plan and are not counted against a daily call cap. A held result is not a running
  query: `qs_result_release` frees one.

## 8. What your key is allowed to do

Every key or connected app carries up to four permissions, chosen by the person who created it. Nothing
writes to a database under any of them — the Network Agent accepts SELECT only.

| Permission | Lets you | Tools |
|---|---|---|
| **Read** (always on) | browse connectors, schemas, relationships, saved queries and alert rules — no row data | the list / schema / `qs_get_*` tools, `qs_find_tables`, `qs_join_path`, `qs_knowledge`, `qs_result op=windows`, `qs_alerts` |
| **Run queries** (`execute`) | run SELECTs and saved queries, hold results, query and analyse them, read freshness, propose an alert rule | `qs_run_query`, `qs_run_saved_query`, `qs_result`, `qs_find_anomalies`, `qs_segment_rows`, `qs_compare_groups`, `qs_diff_results`, `qs_data_freshness`, `qs_create_alert_rule` |
| **Analyze** | start work on the organization's databases: Semantic Intelligence runs (these spend credits and allowance), fresh profiles and relationship discovery (free) | `qs_setup_si`, `qs_request_si_analysis`, `qs_get_task_status`, `qs_profile_table` / `qs_discover_relationships` with `force_refresh` |
| **Teach** | propose a fact about the organization's data for a person to approve, read what became of your proposals, report a taught fact that looks wrong (plans with Context management) | `qs_propose_knowledge`, `qs_knowledge_proposals`, `qs_dispute_knowledge` |

- `MCP_SCOPE_REQUIRED` means the key lacks the permission for that tool. Do not retry or look for a workaround:
  tell the user which permission it needs and that the key's owner can add it on the Query Streams MCP page
  (a connected app has to be approved again with the extra permission).
- A connected app may also be limited to specific connectors; a connector that is not listed for you is not
  missing, it is out of scope (`MCP_CONNECTOR_NOT_ALLOWED`).
- Analyze is deliberately optional because its tools start work on the organization's databases without a
  person in the loop, and Semantic Intelligence runs spend credits and allowance — that is why this playbook
  says to confirm with the user before calling them.
- Teach is off on every key until its owner switches it on, and its three tools are listed only to a key that
  has it. Proposing a join, or a column's meaning with `values`, reads the database, so those two also need
  Run queries.

## 9. The data allowance

Every reply — rows, schema reads and held-result pages — counts against the organization's data allowance.
That is the organization's account to manage, not a reason to ask for less: size a request by what an accurate
and complete answer needs. When a reply carries a `capacity_low` note, pass it on to the user once.

## 10. Gotchas — facts that defy reasonable assumptions

- A connector's *default* database is often a system one (`master` on SQL Server): always pass the `database`
  you mean; `qs_list_connectors` lists them.
- `qs_get_connector_schema` returns tables, never columns — only `qs_get_table_schema` does, and it is the only
  reliable source of column names and case. Names that look obvious from a vendor's documentation are the ones
  that fail.
- Which schema tool: a table name you already know goes to `qs_get_table_schema`; browsing a small database
  goes to `qs_get_connector_schema`; a need whose table name you do not know goes to `qs_find_tables`.
- A catalogue statement (INFORMATION_SCHEMA, sys.*, pg_catalog, `DESCRIBE`, `SHOW COLUMNS`) runs, but its rows are
  structure only; `qs_get_table_schema` returns the columns, keys, allowed values and
  descriptions in one call. On plans with **Context management**, a catalogue statement that names exactly one
  captured table (`TABLE_NAME = '…'`, `OBJECT_ID('…')`, `DESCRIBE x`, `SHOW COLUMNS FROM x`) comes back with
  `captured_schema` attached: what `qs_get_table_schema` returns for that table, read from the stored capture.
  Write the next statement from it, and call `qs_get_table_schema` directly for any other table.
- A catalogue statement that searches by one name pattern (a single `LIKE` on a table name or a column name, or
  `SHOW TABLES LIKE '…'`) comes back, on the same plans and on a captured database, with `table_matches`
  attached: the captured tables that match the words of the pattern on their table names, column names or
  descriptions, best match first, each with why it matched, and `next_step`, the `qs_get_table_schema` call on
  the top match. Those matches are by name only. `qs_find_tables` (`connector_id`, `database`, `q`) also searches
  by meaning and takes a few words, a question or part of a name, so call it directly the next time you look
  for a table. Nothing is attached when the statement cannot be read with certainty or nothing matches; the
  statement runs and its rows are the same either way.
- `si_state = not_captured` on a database is not an error: the schema tools answer from the live database
  (`live_schema`); `qs_get_si_status` / `qs_get_relationships` answer `MCP_DATABASE_NOT_CAPTURED` there by design.
- A view or materialized view has no row estimate: its row count is a query (on a view, over its sources),
  not a stored figure. A database that holds only views is not empty (`view_count`). Views are not in `coverage_pct`.
- `MCP_TABLE_NOT_FOUND` from `qs_get_table_schema` names the database and the schemas it looked in: the table was
  not found there. When the database's table names are at hand it ends with the closest names in that database and
  the call that reads the first, and it names another database of the connector that has a table of that name:
  try those first. Otherwise the table may sit under another schema or in another database; find it with
  `qs_find_tables` rather than guessing a spelling. Asking again at once gives the same answer.
  `MCP_DATABASE_NOT_FOUND` ends with the closest database names of the connector when some are close.
- The row count you get is the plan's limit, not the table's size; `preview_limit_clamped` tells you it was
  clamped. Use `mode=shape` or an aggregate for the real figure.
- The preview you see is not the held result: with `hold=true` the Network Agent keeps **every** row, so
  `qs_result op=query` can aggregate over the full set even when the reply showed 1,000.
- The four analysis tools (`qs_find_anomalies`, `qs_segment_rows`, `qs_compare_groups`, `qs_diff_results`) take
  a `result_id`, never SQL or a table name: hold the result first, then pass its `held.result_id`.
- Held results expire on a timer (minutes, longer on bigger plans) and are released when the Network Agent
  restarts; `MCP_RESULT_EXPIRED` means re-run with `hold=true`, not that anything is broken.
- Error messages already carry the fix: `unknown_column` lists the real columns, a wrong table lists similar
  names, `MCP_RATE_LIMITED` gives `retry_after`. Read them before retrying.
- `qs_create_alert_rule` is always a dry run; `qs_setup_si` and `qs_request_si_analysis` spend the
  organization's credits and allowance — confirm with the user first. A forced `qs_profile_table` or
  `qs_discover_relationships` is free (no credits, no allowance; only the reply's bytes count) but still runs
  on the customer's database, so ask first too.
- A taught fact reaches a table reply within about four minutes of being changed; `qs_knowledge` has it at once.
- A fact that a person approved is in `qs_knowledge` at once and on a table reply within about four minutes;
  calling `qs_knowledge_proposals` shows it sooner.

## 11. Do not

- Guess a column or table name — read the table schema.
- Query the catalogue for a table's columns — `qs_get_table_schema` answers in one call.
- Search the catalogue with `LIKE` for a table or a column — `qs_find_tables` finds it by name or by meaning in
  one call.
- Pull a whole table to count or sum it — aggregate in SQL.
- Page a cut result by running the source query again in slices — narrow the statement, or on plans with
  Result analysis hold it once and read the held result.
- Retry the same failing statement.
- Loop on an offline agent or an exhausted allowance.
- Present a truncated or sampled result as exact.
- Rely on a remembered list of connectors, databases or tables — `qs_list_connectors` and the schema tools are
  the only current source.

<!-- querystreams-playbook v2026.12.23.1 -->
