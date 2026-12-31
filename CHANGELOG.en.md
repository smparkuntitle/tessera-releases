# Tessera Changelog

[한국어](CHANGELOG.md) · **English**

## 0.25.0 — 2027-01-01
Schema Diff and migration review have been redesigned from the ground up with live connection/DB/schema pickers, a change-first three-column tree, synthesized syntax-highlighted DDL diffs, a collapsible SQL drawer and broader real-world DDL generation.

### Improvements
- Live pickers and quick entry: choose connections, databases and schemas from dropdowns, including two databases on the same server. Open Schema Diff from sidebar menus or the command palette, and keep the current report if an unrelated connection disconnects.
- Change-first tree and wider workspace: identical objects start hidden with changed items first and child changes rolled up onto parent tables. Compact toolbars and a collapsible, resizable SQL drawer give much more room on `1280×800` screens.
- Synthesized DDL and highlighted diffs: inspect tables as synthesized `CREATE TABLE` DDL instead of raw catalog dumps, and compare column attributes with localized labels across all six engines. `DDL diff` adds syntax highlighting, changes-only view and collapses empty sides.
- SQL drawer, jump navigation and risk modal: review line numbers, syntax highlighting and red-marked risky lines in the drawer, and click between tree rows and SQL lines. Include missing prerequisites in one click and approve risky SQL in a modal without hiding the tree.
- Broader migration SQL coverage: generate DDL for types such as `UUID`, `JSONB`, `TIMESTAMPTZ`, `NUMERIC`, `ENUM`, defaults and auto-increment, plus opt-in `ALTER COLUMN` and `DROP` statements. Oracle `IDENTITY` internal sequence drift and SQLite session column drops are also fixed.
- Narrow layouts, contrast and host privacy: switch to List and Details tabs on narrow windows or 130% scale so apply checkboxes and actions stay unclipped, with uniform disabled contrast. Auto-generated host names from unnamed connections are omitted from SQL comments and file names.

### Good to Know
- Schema Diff never executes SQL automatically against the target database; it only copies, saves as `.sql` or opens a target DB tab. View and sequence creation, `CASCADE` drops, mismatched column collations and ambiguous names remain manual review items.
- DDL changes made by external tools or other sessions are not detected automatically; use [Compare again] to refresh. ClickHouse supports schema comparison and detail inspection only and does not generate migration SQL.

## 0.24.0 — 2026-12-31
Run queries across multiple databases from one data source, pin default query schemas, use a multi-line Valkey/Redis query editor, review expanded schema diffs with selective migration SQL, enjoy new result tools, and scroll searched `BLOB` grids much faster.

### Improvements
- Multi-database execution: switch the target database within the same data source and run queries without reopening the connection settings (PostgreSQL, and SQL Server with the multi-database option on).
- Default query schema pinning: pin a default query schema per connection or database so the toolbar, sidebar, autocomplete and F12 go-to-definition follow it.
- Multi-line Valkey & Redis query editor: write and run multi-line commands like SQL, review and approve write or dangerous batches, and restore closed tabs and the previous session.
- Expanded schema diff and selective migration: browse tables and children in a tree with trigger/routine, column-attribute and line diffs, then copy, save as `.sql` or open selected migration SQL in a target DB tab.
- Result copy, vertical row compare, named binds and pinned history: copy JSON, `SQL WHERE` or `SQL UPDATE`, compare 2 to 16 rows vertically (differences only), bind values by names in double curly braces (except ClickHouse), and filter pinned history or open masked SQL after confirmation.
- Faster searched `BLOB` scrolling: in synthetic macOS tests with 192 rows of 64 KiB `BLOB` data under active search, the first draw of newly visible rows ran over 10x faster (94.6 ms to 1.47 ms for an early match; 87.4 ms to 4.62 ms for a full scan).

### Good to Know
- The Valkey and Redis query editor was verified against standalone servers; full-scan commands (`KEYS`, `HGETALL`, `SMEMBERS`, full `LRANGE`) are blocked with `SCAN` or range hints. Schema migration leaves view and sequence creation, string defaults, and table, view, routine or sequence drops to manual review.
- Performance figures come from headless macOS synthetic tests excluding server round trips and display presentation; `BLOB` search speedups vary with match position and payload size.

## 0.23.0 — 2026-12-30
Narrow windows and 130% text scaling now have cleaner layouts, contrast and keyboard controls. Large binary (`BLOB`) previews, the hex viewer and Redis/Valkey binary drafts are also faster.

### Improvements
- On narrow windows or at 130% scale, the English sidebar keeps [New folder] and [Add connection] visible, and you can operate the sort menu and buttons with `Tab`, `Enter` and `Space`. The results toolbar wraps into two rows so the first row stays visible in the default layout, and result comparison folds options on narrow windows.
- The cell editor, edit review and hex viewer dialogs now keep their header and footer actions fixed while the body scrolls. At enlarged scales, we fixed overlapping hints in object search, clipped actions in schema diff and ERD, hidden delimiter and ISO options in export, and comment hints and default examples in table structure.
- For newly calculated column widths at larger scales, result headers now show primary key and filtered column names ahead of type labels, and the disabled [Compare] button has higher contrast. Multi-cell selections outline the outer range while distinguishing the active cell and right-click target, and danger or transaction dialogs focus [Cancel] initially.
- For large binary (`BLOB`) cells in the results grid, Tessera now formats only the prefix needed for the 500-character preview. In synthetic tests on Apple M1 Pro, 1 MiB first-frame display dropped from 35.0 ms to 0.25 ms (about 99% less) and scrolling 64 KiB rows dropped from 49.3 ms to 1.54 ms (about 97% less). Copy and search still use the full value.
- The cell viewer now writes hex dumps into one buffer and streamlines plain ASCII line widths. In synthetic tests on Apple M1 Pro, opening a 64 KiB hex view dropped from 3.35 ms to 0.38 ms (about 89% less), and reflowing lines for the same formatted text took about 81% less time.
- In the Redis and Valkey editor, Tessera now writes lowercase hex into one buffer and reuses validated UTF-8 text. In synthetic tests on Apple M1 Pro, loading a 1 MiB binary draft dropped from 33.3 ms to 2.53 ms (about 92% less), and loading a 64 KiB UTF-8 draft took about 19% less time.

### Good to Know
- Scrolling large binary (`BLOB`) results while search is active still inspects full values and can take longer. The timings above come from macOS single-operation tests excluding server round trips and final display presentation.
- Because danger and transaction confirmation dialogs focus [Cancel] initially, `Enter` and `Space` cancel on key release. `Esc` still cancels on key press; to run an action from the keyboard, press `Tab` to move to the action button first.

## 0.22.0 — 2026-12-27
Filtering and time search on timestamp columns are faster, and so is sorting columns with only a few distinct values. `INSERT` and JSON exports with reordered or hidden columns and SQL Server result decoding also do less work.

### Improvements
- Filtering a timestamp column with [Filter by this value] or [Exclude this value] takes about 88–91% less time on Windows and 66–70% less on macOS. On our Windows test PC, [Filter by this value] went from 25.3 ms to 2.4 ms for 20,000 rows and from 127.9 ms to 14.3 ms for 100,000 rows. These times don’t include drawing the results.
- Sorting 100,000 rows by a timestamp column with only a few distinct values takes about 74% less time on Windows and 30% less on macOS. Searching 100,000 timestamp rows by an `HH:mm:ss` time also takes about 55% less time on Windows and 53% less on macOS. Blank filter boxes now skip unnecessary column type inference.
- Exporting results with reordered or hidden columns, or saved edits, to `INSERT` or JSON now writes row values directly without cloning them, cutting memory allocations. On macOS with 100,000 rows and 20 columns, export times fell by about 41–42% for `INSERT` with reordered or hidden columns and 38% for JSON with reordered columns. Exporting repeated timestamp values to JSON also avoids intermediate strings and repeated conversions, taking about 29% less time.
- Decoding SQL Server query rows no longer allocates temporary lists per row and formats date and time values directly. In offline 100,000-row, 20-column tests on macOS, row decoding took about 49% less time with no date/time columns, 45% less with one, 68% less with 20, and 29% less with 20 `DATETIMEOFFSET` columns. End-to-end TLS fetches of 100,000 rows and 20 date/time columns from a test SQL Server also took about 41% less time.

### Good to Know
- Sorting a timestamp column with many different values can take about 2–5% longer than before. For 100,000 rows, that is about 0.3 ms on macOS and 3–4 ms on Windows.
- SQL Server queries with few or no date/time columns may take about as long to fetch as before. In our test with no date/time columns, fetching took about 3% longer.

## 0.21.0 — 2026-12-27
Edit multiline text and raw JSON, find tables by column name and reopen closed SQL tabs. You can also compare results and import and export data faster.

### What’s New
- Edit multiline text and raw JSON in the cell viewer or row details form. Click [Apply], then review your changes before saving.

![Raw JSON in the cell viewer with a syntax error location and the Apply button](assets/v0210-viewer-edit.webp)

- Press `F12` or right-click a table or view in the SQL editor to open it; if you name another SQL Server database, Tessera won’t open a table of the same name in the current one. In object search, switch to [Column name] and choose [View data]. For SQLite, Tessera skips broken views. Neither feature is available for ClickHouse.

![Column name search results with View data buttons for matching tables and views](assets/v0210-column-search.webp)

- Right-click a cell to filter results locally with [Exclude this value], [Show only NULLs] or [Exclude NULLs]. Excluding a value also hides NULLs. You can copy selected values as a SQL `IN` list in your database’s dialect.

![Cell menu with Copy as IN list, Exclude this value and NULL filters](assets/v0210-filter-in-menu.webp)

- Press `⌘⇧T` or `Ctrl+Shift+T`, or choose [Reopen Closed Tab] in the command palette. Tessera keeps up to 10 recent SQL tabs in memory, with an 8 MiB limit on their combined SQL, and reopens the most recent one first. If the profile’s database engine changed, the tab opens disconnected.
- Choose Korean or English at the top of the changelog in About to switch the language of the notes without changing the app language.

![English release notes for 0.21.0 selected in the Korean About dialog](assets/v0210-about-lang.webp)

### Improvements
- CSV and TSV exports write row values directly without cloning them, reducing memory allocations. Export times fell by about 48–59% with reordered or hidden columns and 9–22% with saved edits in the original column order.
- When comparing results while ignoring case and leading or trailing spaces, Tessera converts and hashes text keys less often. Comparing 100,000 rows took about 54–58% less time with text keys and 37% less with mixed keys.
- Tessera builds the tab list once per redraw and reuses the group index. With 200 tabs open, switching tabs and sorting the menu took about 54–55% less time.
- Imports now use an index to find duplicate Upsert keys and copy ordinary CSV data in spans. For 100,000 rows, duplicate checks took about 92–98% less time and CSV preparation about 80% less. These figures cover local preparation only. Leave [Batch (rows)] blank for the default. For PostgreSQL, Tessera adjusts it to the column count, up to 1,000 rows, or 500 when skipping errors. Importing 100,000 rows into a three-column table took about half as many round trips and 28–43% less time with 0–20 ms of added latency.
- For Oracle, Tessera groups foreign key lookups by owner and prefetches results for narrow queries. With a warm cache and 20–50 ms of added latency per round trip, individual detail queries for tables with many foreign keys or `NOT NULL` constraints took about 42–50% less time. At low latency, full details can take longer than before. The first switch to full details after a shared pool flush can also take longer.

### Fixes
- When you copy or export one result as `INSERT` statements, Tessera preserves backslashes in MySQL. For PostgreSQL, it escapes backslashes and uses `decode` for binary values. In SQL copied from MySQL edits, `WHERE` keys containing backslashes use hexadecimal literals to avoid collation errors.
- Query history now masks string arguments to MySQL `AES_ENCRYPT` and `AES_DECRYPT` while preserving similarly named identifiers outside those calls.
- For PostgreSQL, Tessera now uses one conversion path for Boolean bind values. Local filters distinguish integers above `2^53` and match timestamps with fractional seconds, `NaN` and infinities by their displayed values.

### Good to Know
- Closed SQL tabs stay in memory only, up to 10 tabs and 8 MiB of SQL in total. The oldest tabs drop off first, and quitting clears the list.
- After an Oracle shared pool flush, expanding a table and switching to full details can take longer while the server parses each statement for the first time. This is a one-time cost per statement.
- [Filter by this value] compares timestamps to the second as displayed. This can take longer on 100,000 rows. Tessera runs the filter in the background above 20,000 rows.
- For MySQL `AES_ENCRYPT` and `AES_DECRYPT`, history masks literals inside the parentheses along with the key. The SQL sent to the server is unchanged.

## 0.20.1 — 2026-12-26
This release strengthens safeguards for connections and file handling. Read-only checks and MySQL certificate verification are stricter, and you can expand the full SQL before running change statements. You can also guard against spreadsheet formulas when exporting to CSV or TSV. We cut repeated work in PostgreSQL queries and imports, and in copying and exporting results with saved edits.

### What’s New
- You can turn on [Guard against spreadsheet formulas] when exporting results or a table to CSV or TSV. It adds a single quote (`'`) before cells that a spreadsheet may read as formulas, so those cells will differ from the original values. The option is off by default. If you export with it off, or copy results as CSV or TSV, Tessera tells you how many cells are affected.

![CSV export preview with the spreadsheet formula guard option](assets/v0201-export-formula.webp)

- In the confirmation dialog for change statements, click [Show full SQL] to see everything the summary leaves out, including comments. Click [Hide full SQL] to return to the summary. The summary now skips leading comments and shows the first line that will actually run.

![Full SQL and comments expanded before a change in production](assets/v0201-change-confirm.webp)

### Improvements
- We removed the long explanations from the [Total] time details in the SQL results footer and from the timing tooltip on in-memory screens. Both are now sized to fit their contents.

![Compact timing breakdown opened from Total in the SQL results footer](assets/v0201-timing-popover.webp)

- For PostgreSQL queries with a display row limit and no bind variables, Tessera now makes fewer round trips to the server. Large imports prepare the same `INSERT` statement once and reuse it.
- When the Oracle server has nothing cached, expanding a table in the sidebar for the first time now loads its columns and keys faster. After that, tables with many foreign keys or `NOT NULL` constraints can take longer to expand than before.
- The import dialog now reads files in the background. If you close it or choose another file, Tessera stops the read in progress. It also parses an XLSX workbook only once for the initial check.
- Copying results that contain saved edits you haven’t refreshed yet is now faster. If you haven’t moved or hidden any columns, exporting them is faster too and allocates less memory, because Tessera no longer clones the values of unedited rows.
- Before you refresh a result with saved edits, Tessera now converts the saved values to the column’s data type and includes them in [Compare]. For SQLite and ClickHouse, it leaves the types of saved values unchanged.

### Fixes
- We closed gaps where a read-only connection could mistake a write for a query. Checks are now stricter for Unicode identifiers in PostgreSQL, executable comments in MariaDB, and `EXPLAIN` in Oracle and SQL Server.
- When you specify a CA certificate file for MySQL, both [Verify CA] (`verify-ca`) and `verify-full` now trust only that CA. Local MySQL connections stay on TCP instead of switching to the Unix socket reported by the server.
- We updated the bundled SQLite to `3.55.0` and turned on its defensive mode (`DEFENSIVE`). We also fixed cases where reading excessively nested JSON or SQLite views could crash the app.
- When you change or remove a column default in SQL Server, Tessera now correctly quotes existing constraint names that contain special characters. Dumps for SQL*Plus and sqlcmd also quote names and text for each CLI, and SQL*Plus dumps split long text across lines.
- [Copy SQL] in the results editor now writes values as literals suited to your database. It no longer mistakes characters such as `?` or `$1` inside names or strings for bind placeholders.
- We added limits on how much an import can read into memory. For XLSX, the uncompressed total of everything except the sheets can be up to 512 MiB. For CSV, a single record can be up to 64 MiB.
- In production or when the environment is unknown, in-memory screens mask search text and hide key names in hot keys and memory analysis. Keys with names containing `pwd`, `credential` or `private_key` are now treated as sensitive and masked too.
- We expanded the masking of passwords and other credentials in query history and error notifications. Updates are requested only from the official release repository, and Tessera checks again just before installation that the file is the one whose signature was verified.

### Good to Know
- To use `verify-ca` with MySQL, you must specify a CA certificate file. To use the built-in public roots, choose `verify-full` and clear the CA file field—when a CA file is set, even `verify-full` trusts only the CAs in that file.
- Tessera connects to local MySQL over TCP (`127.0.0.1`) and no longer switches to a Unix socket automatically. If your server accepts only socket connections, enable TCP.
- With SQLite `3.55.0` and defensive mode, Tessera can’t open SQLite files that contain a view with an expression depth over 1,000. The file itself is left unchanged.
- When you export for SQL*Plus or sqlcmd, Tessera skips tables whose names contain control characters or whose definitions can’t run safely in the CLI. To export those tables too, change the target to [Tessera editor].
- XLSX files can’t be opened if everything except the sheets adds up to more than 512 MiB uncompressed. If a CSV file has a record larger than 64 MiB, Tessera stops there and reports the row number.
- For MySQL, Tessera now rejects connection init SQL whose string literals contain a backslash (`\`), and refuses to request an execution plan for SQL that could be parsed as multiple statements depending on server settings.

## 0.20.0 — 2026-12-24
We’ve cut down on unnecessary server requests to ease the load on databases and in-memory stores. You can see how much time went into querying and how much went into drawing the results, with no extra requests. You can also stop `EXPLAIN ANALYZE` while it runs. We’ve improved keyboard navigation, focus, password masking and confirmation dialogs throughout the app.

### What’s New
- The SQL results footer shows [Total], [Query] and [Render] times. Click [Total] to see time to [First row] or [First batch], along with [Fetch], [Setup and handoff] and [Render]. Tessera measures these times locally without another server round trip.

![Query and render times in the SQL results footer](assets/v0200-timing-footer.webp)

- The in-memory store footer also breaks down [Total], [Engine response] and [Render] times. [Engine response] includes connecting, server work, network transfer and parsing the response.

![Large keys and timing details in Memory analysis](assets/v0200-kv-timing-ux.webp)

- Click [Stop] to request cancellation of a running operation such as `EXPLAIN ANALYZE`. If Tessera can’t retrieve the plan, use [Copy error] to copy the error message.

### Improvements
- Opening the confirmation dialog for a `DELETE` or `UPDATE` without a `WHERE` clause no longer runs `SELECT COUNT(*)` automatically. Click [Count affected rows] when you need a count and [Stop counting] to interrupt it.

![Optional row count before a DELETE without a WHERE clause](assets/v0200-dml-guard-optin.webp)

- For ordinary Oracle queries, Tessera now checks whether it can use `ROWID` for editing only if needed after the results arrive. It reuses a successful check for the same table on the same connection and schema for up to 60 seconds.
- In-memory screens turn off live automatic refreshes when the window loses focus or you switch tabs, and pause them while a dialog is open.
- We improved keyboard focus and narrow-window layouts in the row detail form, sidebar, settings import, schema comparison and in-memory screens.
- We reduced allocations and repeated work when looking up translations and theme colors, converting history data to hexadecimal (base 16), copying memory analysis tables as TSV and building autocomplete menus for large schemas.

### Fixes
- Connection error banners and dialogs show a safe summary and error code first, and you can expand details in the connection dialog. Tessera masks credentials such as passwords in connection strings and withholds raw messages when it can’t safely hide a token or password.

![Connection error details with credentials masked](assets/v0200-conn-error-safe.webp)

- Tessera asks before discarding unsaved changes when you press `Esc` in the snippet editor, click [Discard all] in the results editor or reset structure edits.
- The table of large keys in memory analysis reserves space for the copy button. Column widths stay fixed when you hover over a row or move keyboard focus to the button.

### Good to Know
- To protect uncommitted changes, counting is unavailable in manual-commit tabs and tabs with an open transaction. If a query reached the display row limit or took more than 10 seconds, saving edits leaves the saved values read-only and prompts you to refresh. Lighter queries still refresh automatically after saving when it’s safe to run them again.

## 0.19.2 — 2026-12-24
The in-memory store screens for Redis, Valkey and Memcached now separate settings from action buttons so you can find your way around on your first visit. Drag the divider to resize the key list. In Memory analysis, you can open large keys, copy tables and see usage by prefix even on managed serverless deployments. In both dark and light modes, [Delete] is now bright red, and confirmation dialogs for risky actions are wider.

### Fixes
- Memory analysis for Redis and Valkey now shows totals by prefix even when a managed serverless deployment does not support `MEMORY USAGE`. Tessera adds up value sizes (`value_bytes`) and element counts (`elements`) separately.

### What’s New
- In the Data Browser, drag the divider between the key list and the value preview to resize the list. With the divider focused, use `←` and `→` for small steps or `Shift+←` and `Shift+→` for larger steps. Use `Home` and `End` for the minimum and maximum widths. Press `Enter` or double-click the divider to restore the default width of 320px. Tessera remembers the width the next time you open the app.

![Adjustable divider between the key list and value preview](assets/v0192-kv-browser.webp)

- The [Top 50 big keys] table on the Memory screen now shows four columns labeled Key, Node, Usage and Actions. Nodes appear by role and number, such as `Primary N1`. Click a row or [Show details] to open the key’s value.
- Use [Copy row] for one row, [Copy top keys] for the entire table of large keys in the selected unit, or [Copy prefix table] for the totals by prefix. Paste the tab-separated values (TSV) directly into a spreadsheet.

![Memory by prefix and a large key table with details and copy buttons](assets/v0192-kv-memory.webp)

### Improvements
- A short tip at the top of each in-memory screen explains what you can do there. We removed duplicate buttons and grouped settings such as View, Type, Keys per scan, Sample keys, Time limit and Duration. Vertical dividers and spacing set the action buttons apart, including [Scan], [Exact get], [Sample] and [Review MONITOR].

![Observation duration and a separate button to review MONITOR](assets/v0192-kv-monitor.webp)

- In both dark and light modes, buttons for destructive actions such as [Delete] now use white text on a solid red background for better contrast. [Cancel] gets focus first in deletion dialogs.
- Tessera asks for confirmation before you unlock writes, clear console history or the session’s key list, or remove an unresolved record. It also warns you before you close an editor or leave a screen with unsaved changes. Before sampling in production or taking a large sample, you can review the potential impact on the server.

![Connection removal dialog with focus on Cancel and a red Delete button](assets/v0192-danger-delete.webp)

### Good to Know
- In production or when the environment is unknown, Tessera masks key names and prefixes in Memory analysis and in copied tables. You can’t open a masked key or copy its row individually. When you copy a table, Tessera adds a leading apostrophe to values that a spreadsheet might interpret as formulas.

## 0.19.1 — 2026-12-23
Valkey and Redis connections work again on clusters and managed serverless deployments. Choose authentication, enter the cluster host and port, and toggle TLS or paste a JDBC URL with SSL options. In the key browser, load 100 to 2,000 keys at a time and search beyond the first batch by typing part of a key name.

### Fixes
- When you connect directly to a Valkey or Redis cluster, Tessera discovers shards and read replicas from a single seed endpoint. It supports ports `6379` and `6380` on managed serverless deployments and sends the TLS server name (SNI) for shared proxies and nodes listed by IP address. Tessera still blocks redirects to undiscovered nodes and connections to unauthorized internal addresses.
- Type `order` without wildcards such as `*`, `?` or `[` to search for `*order*`. The scan continues past empty batches even when the first batch has no matches. If a message says there are more keys to scan, choose [Find more]. [Exact get] uses the name exactly as you typed it.

### What’s New
- In the in-memory connection form, choose [None], [Password] or [User and password] under Authentication. You can enter the host and port on the same line in cluster mode too.
- Select [Use TLS / SSL] on the [General] tab or paste a URL such as `jdbc:redis:cluster://cache.example:6379?ssl=true`. Entering an ElastiCache Serverless host turns on TLS automatically. Connection errors now distinguish TLS, authentication and cluster topology problems from an unreachable server.

![Cluster host and port, TLS settings and authentication options](assets/v0191-kv-connection.webp)

- Use [Keys per scan] at the top of the Valkey and Redis key browser to load `100`, `200`, `500`, `1,000` or `2,000` keys at a time. The default is `500`.

![Key browser with a search pattern and five batch size options](assets/v0191-kv-browser.webp)

### Good to Know
- To connect to a Valkey or Redis cluster, enter the host and port of one node. For multiple nodes, separate addresses with commas in the host field. Addresses without a port use the value in the port field.
- If you know part of a key name, type it in the search box. If you know the full name, use [Exact get] to open that key. When you filter by type, the engine sets the number of keys per scan.

## 0.19.0 — 2026-12-23
Search databases and in-memory stores in one place. Select cells to explore their distribution, or copy a table directly to another connection.

### What’s New
- Choose Add connection in the sidebar to see 7 databases and 3 in-memory stores with their official icons. Type a name to filter the list or use the arrow keys, then press `Enter` to select an engine.

![Searchable list of databases and in-memory stores](assets/v0190-conn-picker.webp)

- Redis, Valkey and Memcached connections now have 4 tabs for General, SSH tunnel, TLS / mTLS and Advanced · Masking. Enter the host and port on the same line and test the connection before saving.

![Standalone Redis connection settings for a session cache](assets/v0190-kv-connection.webp)

- Identify the engine by its 16 px icon in the sidebar and the connection chip at the top of the window. Right-click a connection or press `Shift+F10` and choose Connection details to copy the endpoint or edit the connection.

![MariaDB connection details and copy address button in the sidebar](assets/v0190-sidebar-info.webp)

- Select cells in a result grid to see the sum, average, minimum, maximum and distinct count below the grid. Choose Show distribution to see where values in a column cluster.
- Right-click a table and choose Copy to Another Connection. Pick an existing table on an open connection and map the columns to transfer data without an intermediate file. Append rows or update matching keys, and choose whether to roll back on error or skip rejected rows.

### Improvements
- On an Apple M4, median time to build the folder tree for 5,000 keys fell by 60.5%, from 0.286 ms in 0.18.0 to 0.113 ms in this candidate.
- Median time to add the same keys to the list fell by 75.0%, from 0.321 ms to 0.080 ms. The difference exceeded the variation in our same-version A/A comparison, but that comparison was too noisy to confirm a repeatable gain.
- Compared with 0.17.0, median Korean text search time in a candidate build fell by 20.346% across 10,000 cells and 20.150% across 100,000 cells. Numeric search across 100,000 cells took 62.0% less time than in 0.17.0 and 62.9% less than in 0.18.0. We found no consistent improvement for Korean text across 1,000,000 cells.
- In a benchmark using sample Oracle catalog rows, building both schemas for comparison took a median of 1.729 ms, down 34.3% from 2.633 ms in 0.18.0. This excludes time waiting for the server.
- Copying 100,000 rows directly between separate SQLite files took 159.9 ms, 47.3% less time than the 303.5 ms for CSV export and import. A separate run took 133.3 ms and 246.3 ms respectively, a 45.9% reduction.
- In a Release build, pre-rendering the 20 brand icon slots across both themes took a median of 3.56 ms over 5 fresh processes. The largest allocation measured on a cached lookup was 0 B.
- After the first edit syncs the tab state, ordinary keystrokes no longer repeat that work. Both a 20-keystroke test and a separate 1-keystroke test recorded `BINDING_SYNCS == 0`.

### Fixes
- Fixed a type error when copying a mix of `NULL` and binary values from SQLite or PostgreSQL into a SQL Server `varbinary` column.
- Bars with equal counts now have the same height even when their labels differ in length.
- Session Monitor pauses automatic refresh while a dialog is open. On Oracle, permission to read the session list alone no longer counts as permission to control sessions.

### Good to Know
- Canceling another session’s query and terminating a session remain disabled in this version of Session Monitor.
- Table copy cannot target the same SQLite file, a read-only connection or ClickHouse. If the commit outcome is unknown, check the destination table first. Tessera does not retry automatically.
- We waited at least 12 seconds after the last input before measuring 65 seconds of idle time on Windows with SQLite connected. Actual waits across alternating runs of both versions were 24.2–25.2 seconds. In all 6 runs of this candidate, 3 each with and without editor focus, we recorded 0 VSync wakeups, 0 UI thread wakeups and 0 fps.

## 0.18.0 — 2026-12-22
See which session is holding up a query in Session Monitor. Compare two result sets cell by cell and see how the execution plan changes after you edit your SQL.

### What’s New
- Open Session Monitor with `Ctrl+Shift+M` (`⌘⇧M` on macOS), from the Query menu or from the command palette. It supports PostgreSQL, MySQL, MariaDB, Oracle (11g XE and 19c), SQL Server and ClickHouse.
- A separate read-only connection collects session data. It leaves your transaction intact, even if it has already failed in PostgreSQL (`25P02`). On all five databases other than ClickHouse, the blocking tree shows which sessions hold up others, subject to your permissions.
- Refresh manually or choose an automatic refresh interval. Polling stops when you switch away from the monitor tab or close it. Tessera leaves monitor tabs out of the saved session when you quit.

![Blocked PostgreSQL session and its UPDATE statement in Session Monitor](assets/v0180-session-monitor.webp)

- With at least two results in one tab, choose Compare to see unchanged, changed, added and deleted row counts and the old and new values in each changed cell. The summary flags a limited comparison if either result was truncated or only partially loaded.
- Match rows by position or key columns and columns by name or position. Ignore leading and trailing spaces or letter case, or show only differences. You can swap A and B, rerun the comparison, copy the differences or save them to a file.

![Order results compared by order number with changed cells highlighted](assets/v0180-result-diff.webp)

- On an Apple M4 under low load, we timed five comparisons per mode in a Release build of the candidate, with 100,000 rows and 10 columns on each side. Excluding input generation, median computation times were 5.29 ms by row position, 44.44 ms with one integer key and 106.25 ms with two text keys ignoring surrounding whitespace and case.
- After requesting two plans in the same tab, choose Compare with previous plan to compare cost, time, estimated rows, full scans and warnings between the previous plan (A) and the current one (B). Markers identify changed, added and removed nodes. If units or measurement types differ, Tessera explains why a metric cannot be compared.
- View ClickHouse 24.8 `EXPLAIN PLAN indexes = 1` output as a tree or graph. The `ReadFromMergeTree` node shows `PrimaryKey` details including keys, parts and granules. Tessera preserves the original `EXPLAIN PIPELINE` text.
- Schema comparison now includes ordinary non-unique indexes (`CREATE INDEX`) and safe column changes, such as allowing `NULL` or increasing column width, in the default export. `CREATE TABLE` statements come before column changes and index creation.
- The default export excludes unique, expression and partial indexes and column changes that could lose a non-default collation. Review these changes and MySQL `VARCHAR` widening manually.

### Improvements
- When you use `CURRENT_SCHEMA` to inspect another owner’s table in Oracle, Tessera reads constraint definitions and columns from separate views. It looks up referenced keys only when the table has foreign keys.
- On Oracle 19c over a LAN, the first full table detail request including the listing took 69.77 s in 0.17.0 and 18.91 s in this candidate, about 72.9% less time. We measured each version once at different times and did not isolate server cache or load effects.
- Excluding the listing, four of five subsequent detail requests for the same table took 155.9–263.7 ms. The other took 4,669.7 ms. Missing segment privileges produced `NoPrivilege` for the size. The detail and segment logs contained no `ORA-01003` errors.
- When you edit long SQL documents, Tessera updates statement boundaries incrementally. We alternated Release builds of 0.17.0 and this candidate on an Apple M4 under low load, collecting 25 samples per version per scenario. Across nine typing scenarios at the start, middle and end of a 5.3 MB document, median batch times fell by 9.7–37.7%. The largest single allocation per keystroke fell from 192 B to 128 B.
- In the same alternating runs, the median time to split 50,000 lines of SQL into statements fell by 18.7%, from 16.96 ms to 13.80 ms.
- On a Windows PC with an AMD GPU and a 1920×1080 display at 60 Hz, we connected to SQLite and alternated 0.17.0 with this candidate. We waited at least 12 seconds after the last input before each 65-second idle run. In all six candidate runs, the VSync and UI threads recorded zero wakeups and Tessera drew no frames (0 fps).
- The public README now lists ClickHouse among the supported databases.

### Fixes
- Each thread now keeps its own session restore report, so parallel tests no longer overwrite each other’s results.
- If a local PostgreSQL tunnel refuses the IPv6 connection to `localhost`, the monitor’s secondary connection retries over IPv4.
- Session Monitor now uses `ROWNUM` on Oracle 11g XE and avoids unsupported `FETCH FIRST` and `CON_ID` references that caused sampling to fail.
- The ClickHouse read-only check now accepts `EXPLAIN PLAN indexes = 1`.

### Good to Know
- For safety, Session Monitor cannot cancel another session’s query or terminate that session in this release. You can still cancel your own running query.
- For ClickHouse, the monitor shows only running queries visible to your account on the current node through `system.processes`. It does not show lock blockers. Session Monitor is unavailable for SQLite and in-memory connections.
- ClickHouse schema comparison remains read-only. Memcached writes (CAS updates) and `MONITOR` execution remain disabled.

## 0.17.0 — 2026-12-20
Connect to ClickHouse to query data and compare schemas. Large pastes and copies are faster, and Tessera uses less CPU while idle on Windows.

### What’s New
- Choose ClickHouse in New connection to start with HTTPS on port `8443`, database `default`, certificate and hostname verification (`verify-full`) and read-only mode. You can also use HTTPS through an SSH tunnel. Plain HTTP is limited to local loopback connections.

![ClickHouse connection with TLS verification and read-only mode enabled](assets/v0170-clickhouse.webp)

- Browse MergeTree tables, views and dictionaries in the object explorer. Preview tables and views, inspect query plans with `EXPLAIN` and compare schemas in read-only mode. For dictionaries, Tessera shows the object name and omits the definition from the creation statement to protect connection details.
- Tessera streams results in `JSONCompactEachRowWithNamesAndTypes` format. Cancel sends a `KILL QUERY` request scoped to your query ID and user. On read-only connections, Tessera checks SQL before execution and sends `readonly=1` to the server.

### Improvements
- On Windows, Tessera pauses VSync waits and cursor blinking when the window is idle. The UI thread no longer checks connection profiles every two seconds. Periodic tasks such as saving wake only when needed.
- On a Windows PC with an AMD GPU and a 1920×1080 display at 60 Hz, we alternated three pairs of 65-second idle runs per scene against 0.16.2, with SQLite connected. We waited at least 12 seconds after the last input and left UI Automation detached. Process CPU cycles per 65 seconds fell from 448.2M to 5.6M with the editor unfocused (about 80×) and from 1,423.3M to 5.1M with the editor focused (about 280×).
- In all six idle runs, Tessera drew 0 fps and recorded zero wakeups on both the UI and VSync threads. Windows reported 0 ms of CPU time in five runs. It records time in 15.625 ms increments, so the ratios use precise cycle counts. We did not measure power consumption.
- The editor, results, in-memory, sidebar, ERD and history benchmarks below compare 0.16.2 with a preview build of this version. We ran Release builds one at a time under low load on an Apple M4. Times cover the specified operations and are medians unless stated otherwise. Ratios use unrounded values.
- At the end of a 5.3 MB SQL document, the 95th percentile for requesting execution of the current statement fell from 5.61 ms to 0.007 ms. We measured after indexing and warm-up, excluding database execution. Undo and redo now share a 64 MiB text budget. The latest five changes are kept even if they exceed it.
- In a separate short query with 5,000 tables and 50,000 columns, the 95th percentile for column suggestions after `t.` fell from 6.25 ms to 0.15 ms. This includes sorting and selecting the top 200 matches. Median time improved by about 42×.
- Pasting 5,000 tab-separated rows into an editable grid took 8.2 ms instead of 15,936 ms when overwriting nine columns (about 1,953× faster). Appending rows with ten columns took 4.1 ms instead of 1,733 ms (about 420× faster).
- When scrolling through a 500 KiB JSON cell, draw time per frame fell from 436 ms to 0.29 ms. We measured 20 frames per version in a 900×700 test window. Scrolling changed from pixel offsets to rows in a virtual list. GPU work and display time were excluded.
- For a result with 200,000 rows and ten columns, the call to release the document returned in 0.007 ms, down from 12.4 ms. Memory cleanup can continue after the call returns.
- With 100,000 rows and six columns, total copy time through the test clipboard write improved by about 5.7–11.5×. Times fell from 4.61 ms to 0.81 ms for one column, 16.15 ms to 2.44 ms for INSERT statements and 22.42 ms to 1.94 ms for the entire grid. The 95th percentile for the UI request to return was under 1 ms in all three cases.
- If Tessera detects a new copy or cut in another app or input field while a large grid copy is running, it discards the late result. In the result form, pressing `Enter` to confirm text with an input method keeps the field open for editing.

![Customer balance results and a clipboard confirmation](assets/v0170-ux-perf.webp)

- Registering 5,000 keys in the in-memory workbench took 0.69 ms, down from 59.6 ms (about 86× faster). Processing one-message batches in a full 1,000-line Pub/Sub buffer was about 12× faster.
- On a local mock TLS server with 20 ms of added latency, all eight `SCAN` runs over 500 keys returned complete, correct type and time-to-live data. Key previews took two round trips instead of five, excluding connection setup. Memory analysis of 2,000 keys fell from 3.50 s to 0.70 s (about 5× faster).
- In a separate LAN test against a real Redis server, each run examined 2,000 keys. All ten runs finished within the 10-second limit, five each for memory and hot-key analysis. Memory analysis displays up to 2,048 result rows.
- Filtering 10,000 sidebar objects as you type took 0.09 ms per keystroke, down from 0.67 ms (about 7.7× faster). With 250 tables and 1,000 relationships, ERD layout was about 1.7× faster. Drawing with pan and zoom in a 1200×800 headless test window was about 2.1× faster.
- Loading 10,000 history entries into memory fell from 65.8 ms to 1.50 ms (about 44× faster). Searching and sorting the 11 matches was about 9.8× faster. These measurements exclude disk reads, decryption and the delay after typing.
- Tessera now splits catalog queries for Oracle schema comparisons. On a LAN, five consecutive comparisons of two Oracle 19c schemas with five and four tables finished without a timeout. The median was 0.805 s and the first run was the longest at 24.691 s. Timing covered snapshot collection through SQL generation. All three Oracle XE runs also finished.
- Cancel a connection test immediately. Changing a connection setting clears the previous result. Closing the window with × saves your latest settings and session.
- The in-memory workbench protects unsaved edits when you switch keys or change the search. The write review shows how much of the 30-second window remains. Once it expires, choose Create new plan.
- Windows screen readers can now follow focus from the connection list to the SQL editor on startup through UI Automation (UIA). The copy notification and its close button, connection family radio buttons and empty results guidance now have accessible names.

### Fixes
- Fixed a collation conflict (`ERROR 1271`) when loading the object tree and details on MySQL 8, MySQL 5.7 and MariaDB with `lower_case_table_names=1`.
- Fixed `ORA-01003` when reopening table details after changing `CURRENT_SCHEMA` in Oracle without permission to read segment information.
- Bulk query exports in PostgreSQL manual commit mode no longer send an unnecessary `BEGIN`.

### Good to Know
- ClickHouse schema comparisons are read-only. Data editing, ERDs, transactions and table imports are not yet supported.
- Memcached writes (CAS updates) and `MONITOR` remain disabled.

## 0.16.2 — 2026-12-19
See what’s new and follow the download in the lower right while you keep working on your SQL.

### Improvements
- A fine border and soft shadow frame the update card. The round close button (×) sits at the top left. Scan up to three highlights or open Release notes for details.
- Update now and Restart to apply span the width of the card. To postpone an update, choose Later or Skip this version below Update now.

![Update card with three highlights, release notes and an update button](assets/v0162-update-card.webp)

- The card stays 360 px wide during downloads. It shows the percentage, downloaded and total sizes, and a rounded 6 px progress bar. On low-end systems and virtual desktops (VDI), the card uses a simple border without a shadow and stays at 0 fps when idle.

![Update download progress above the results toolbar](assets/v0162-update-progress.webp)

- Tessera now updates token and statement positions after an edit as needed. Near the start of a 50,000-line SQL document (about 5.3 MB), median edit times fell from 1.98–2.35 ms to 0.10–0.12 ms. That’s about 17–24 times faster than 0.16.1 and 29–36 times faster than 0.16.0. The largest single allocation was 192 B across edits at the start, middle and end.
- These benchmarks ran on an M4. Each trial applied one edit to a fresh index. This version used the consecutive-input path, skipping the full-text comparison and including visible-token, statement and bracket lookups. Full document checks ran outside the timed section, and the ratios compare different test conditions.
- Copying results now converts batches of rows in parallel. For 100,000 rows and 10 columns, median conversion times for TSV, CSV and INSERT fell from 10.18–10.78 ms to 1.99–2.16 ms. That’s about 4.7–5.4 times faster than 0.16.1 and up to 11 times faster than 0.16.0.
- Parallel sorting now uses sample values to divide rows into groups. Median sort times for 100,000 rows were 0.87 ms for integers, 1.68 ms for text and 2.21 ms for decimals, about 4.1, 4.4 and 2.4 times faster than 0.16.1, respectively. Median search times across a million cells were 0.56–0.85 ms.
- In the in-memory data browser, adding 5,000 keys took 0.32 ms and rebuilding the visible list after expanding one folder to show 150 rows took 0.006 ms. Based on median times, adding keys was about twice as fast as in 0.16.1 and 27 times as fast as in 0.16.0. Rebuilding the list was about 5.7 and 183 times as fast, respectively.

### Fixes
- After you focus the main update button with `Tab`, its white 2 px inner focus ring stays visible when you hover over or press the button.
- Large copies, sorts and searches can finish even if the operating system refuses to start another worker thread.

### Good to Know
- For safety, Memcached writes (CAS updates) and `MONITOR` remain disabled in this release.

## 0.16.1 — 2026-12-19
Switch from customer records to orders and back. Your query tabs and results stay where you left them.

### What’s New
- Each connection has its own workspace. Select a chip in the 38 px title bar to see just that database’s SQL tabs below it. Hover over a chip to see the tab count and unsaved changes. Use keyboard shortcuts or the workspace switcher in the command palette to change connections.
- Each result keeps its scroll position, selection and column widths as you switch tabs. Tessera restores query tabs by connection on startup and can open sessions saved in 0.16.0. In-memory workspaces hide the redundant tab row to keep the header to two rows.

![Connection tabs, query tabs and customer balance results](assets/v0161-tab-in-tab.webp)

### Improvements
- While the app is active, Tessera checks for updates every four hours, down from six. With the default sidebar, working windows of 1100×680 or larger show a non-blocking card at the bottom right, clear of the SQL results toolbar or in-memory status bar. The empty results view keeps the 1360×740 threshold.

![Update card above the toolbar for adding rows](assets/v0161-update-card.webp)

- The editor updates token and statement positions in place and sends separate notifications for text and tab changes. The largest single allocation for a keystroke near the start of a 50,000-line SQL document (about 5.3 MB) fell from about 39.6 MB to 256 B. Autocomplete took about half as long with 500 tables and 5,000 columns.
- Large copies now run in the background. Copying 100,000 rows across 10 columns took under 1 ms of UI thread time, and CSV and TSV serialization took about half as long. Korean text search across a million cells was about 19 times faster. Stable parallel sorting by text was about four times faster on 100,000 rows.
- Redis and Valkey cache TLS settings and reuse connections within each request. An exact key lookup now opens one connection instead of three. Pipelining made memory and hot key analysis about 10 to 16 times faster for 2,000 keys across simulated latency tests and LAN diagnostics with extended timeouts. Tree indexing made appending keys about 13 times faster and collapsing or expanding groups about 32 times faster.
- Oracle Thick mode now fetches up to 512 rows at a time. Fetching 100,000 rows over a LAN took 17.4 seconds, down from 59.4 (about 3.4 times faster), with 197 round trips instead of 1,002. Splitting catalog queries preserved schema comparison results and let queries that hit the 15-second limit in initial Oracle 19c tests finish. Timeouts can still occur depending on network and server conditions.
- Moving the cursor skips a full status bar recalculation. Object search renders about 12 rows at a time even with 10,000 matches. Connection pool checks slow down automatically when idle. The Windows idle test held at 0 fps.

### Fixes
- The update card no longer covers the results toolbar or the in-memory status bar. In narrow windows the single-line banner stays inside the workspace on the right. Switching between the banner and card now keeps sidebar connections in place during a double-click.
- Windows now keeps the window controls visible when reusing a cached view.

### Good to Know
- For safety, Memcached writes (CAS updates) and `MONITOR` remain disabled in this release.
- SQLite still supports editing one cell or deleting one row at a time. Schema comparison still exports only verified safe, additive DDL by default.

## 0.16.0 — 2026-12-18
Find a Redis key, inspect its JSON value and compare it with a row from your SQL results. You can also open local SQLite files and compare database schemas in the same window.

### What’s New
- Starting an edit in the in-memory Data Browser reloads the original value. Redis and Valkey use `WATCH` and `MULTI` to guard against conflicting edits. You can update one Hash, Set or ZSet element at a time when the entire collection can be verified. Loading more than 64 KiB requires your consent, up to 1 MiB. Each confirmation authorizes one write.
- Memory Analysis shows large keys and Memcached slabs, keeping rankings by bytes and item counts separate. Performance shows changes in command statistics between samples and helps diagnose latency. Topology shows coverage of all 16,384 cluster slots, Sentinel status and replication lag.
- In Messaging, subscribe or publish to Pub/Sub channels and browse, add or delete stream entries.

![Redis overview, key prefix tree and JSON value preview](assets/v0160-inmemory-p1.webp)

- Built-in SQLite 3.49.1 lets you open local files and browse tables in the tree without installing anything. Saving and opening a connection bypasses the system keychain. Creating a file requires confirmation and fails if the path already exists. You can open files read-only and read concurrently in WAL mode.
- Enable multi-database browsing for a SQL Server connection to switch databases from a list. The toolbar shows the active database. Tessera discards stale responses after a switch and prevents edits from reaching a table with the same name in another database.
- In Schema Diff, select two connections of the same database type for a read-only catalog comparison. Supported engines include PostgreSQL (including 16 and later), Oracle (including 11g and 19c or later), MySQL/MariaDB, SQL Server and SQLite.

![SQLite schema comparison with separate previews for additions and deletions](assets/v0160-sqlite-diff.webp)

- The default export contains only verified additions such as `CREATE TABLE` and `ADD` for nullable columns. Drops, changes and narrowing conversions stay out of the export. Risky statements require a separate preview confirmation. The comparison tab cannot execute SQL.
- Tessera checks for updates in the background at startup and periodically while running. With the default sidebar, windows at least 1360×740 show a non-blocking card at the bottom right. Smaller windows use a 36 px strip at the top. A wider sidebar raises the width needed for the card. Offline checks stay silent.
- Choose Later to dismiss the offer for this session or Skip This Version to remember your choice across launches. Tessera rechecks the installer’s integrity and path just before restarting and shows a one-time notification after the upgrade.

### Improvements
- Preview collection keys and filter by type with `SCAN TYPE` on supported servers. Expand and collapse key prefixes, then paste a SQL result row with headers to compare it field by field with highlighted, multiline JSON.
- Six Overview cards show key count, memory use, hit rate and more. Slow Commands shows command names while hiding arguments. The shortcut list now covers the in-memory console, and the history panel skips redundant redraws.

### Fixes
- The tab padlock now disappears when you unlock writes. The grid marks carriage returns (`\r`), non-breaking spaces (NBSP), full-width spaces and zero-width spaces at cell boundaries without changing the stored text.

### Good to Know
- In this desktop release, Memcached writes (CAS edits) and `MONITOR` remain disabled for safety.
- SQLite supports `WITHOUT ROWID` tables. When the grid can identify a row and verify its original values, you can edit one non-key cell or delete one row. Inserts and bulk edits are unavailable.

## 0.15.1 — 2026-12-18
Cobalt blue highlights the selected menu item and results tab. Five colors help you spot dips in cache hit rate and spikes in latency.

### Improvements
- Both themes now use cobalt blue in place of teal. Text and controls retain their contrast against the background, with fewer competing highlights to ease eye strain during long sessions.

![PostgreSQL query menu and results tabs with blue selection highlights](assets/v0151-cobalt-ui.webp)

- In a wide window, use the tabs at the top to switch between Overview, Data Browser, Command Console, Monitoring, Clients and Slow Commands for Redis and Valkey. The tabs collapse into a dropdown in narrower windows. Memcached omits Slow Commands.
- As hit rate, throughput or network traffic rises, the bars change from red to orange, yellow, green and blue. Higher CPU usage, latency and memory use indicate more load, so those bars run from blue through green, yellow and orange to red.
- Three horizontal guides, gaps between bars and highlighted tops make heights easier to compare. Each chart shows the current value, minimum, average and maximum in units such as MiB, KiB/s, k ops/s, ms and %. A five-color legend shows which way the scale runs.

![Throughput, hit rate, latency, CPU and slow command charts](assets/v0151-kv-charts.webp)

- Slow Commands groups server execution times into four color-coded cards with cutoffs at 1, 10 and 100 ms. We refined spacing and borders in Overview, Data Browser, Command Console, Clients and the status bar. Screen readers can now identify the target, action summary, warning and confirmation phrase separately before a write.

### Fixes
- Fixed curved edges caused by a thicker border on one side of popup, dropdown and autocomplete items, the Results, Execution Plan and Messages tabs, and edited fields in the row form. Selected items and edited fields now use an even 1 px border and a tinted background.

### Good to Know
- Memory, throughput and network traffic are colored relative to their highest recent reading. A red memory bar alone does not mean the server is out of memory.
- Charts render without multisample anti-aliasing (MSAA), including on virtual desktops (VDI). When you pause monitoring or switch tabs, idle charts stop redrawing (0 fps).

## 0.15.0 — 2026-12-18
Open Redis, Valkey and Memcached alongside your SQL connections. Check when a key expires, spot dips in cache hit rate and investigate slow commands.

### What’s New
- Open an in-memory connection in the sidebar to get a dedicated workspace. Start in Overview to check server health and warnings, then switch to the data browser, command console, monitoring, clients or slow commands. Your SQL tabs and transactions stay in place.
- Redis and Valkey load keys in batches with SCAN. Browse keys by separator or search inside hashes, sets and sorted sets with HSCAN, SSCAN and ZSCAN. For Memcached, enter the exact key to look it up with the Meta command mg.
- Select a key to check its time to live (TTL) and value. String previews are limited to 64 KiB. Inspect JSON and Gzip data or view binary values in hex. For truncated previews, JSON switches to automatic detection and Gzip switches to hex.

![Read-only production Redis connection, key expiry and JSON preview](assets/v0150-kv-workbench.webp)

- The command console starts in read-only mode. On a target that allows writes, unlock it and confirm the plan to create one new key with an expiry. Redis and Valkey use SET with NX and PX to prevent overwrites. Memcached add requires TLS and separate write approval, so it is blocked on default connections.
- Tessera blocks high-risk commands such as KEYS *, FLUSHALL and EVAL before execution. It masks sensitive command arguments and client details and keeps up to 100 console entries in the current session.
- Monitoring separates the latest interval’s hit rate from the cumulative rate. Primary totals for Redis and Valkey exclude replicas. The slow commands view preserves microsecond (µs) timings from Redis SLOWLOG and Valkey 8.1+ COMMANDLOG. Group the loaded records by pattern without querying the server again.

![Monitoring, command console and slow commands side by side](assets/v0150-kv-monitoring.webp)

- In-memory connection settings live in kv-profiles.json, separate from SQL profiles. The encrypted vault rotates five secret slots together for the data server, Sentinel, SSH login, SSH key and TLS key.
- When connecting to multiple nodes through an SSH jump host, Tessera checks allowed addresses and TLS server names (SNI). It supports mutual TLS (mTLS), follows MOVED and ASK redirects in clusters and distinguishes replicas. A detected Sentinel failover locks writes again and invalidates the previous plan.

### Improvements
- Browse and search MariaDB sequences. SHOW CREATE SEQUENCE displays the definition without consuming the next number. Tessera marks SYSTEM VERSIONED tables and blocks edits in the results grid.
- In Oracle, CURRENT_SCHEMA stays visible even when system schemas are hidden. Browse package specifications (PACKAGE_SPEC) and bodies (PACKAGE_BODY) separately and open the DDL for each.
- The results grid reuses visible row information within each frame. Monitoring draws stepped charts with rectangles, avoiding multisample anti-aliasing (MSAA). Idle charts stop redrawing when you pause monitoring or switch away from the tab.

### Fixes
- A pending paste is discarded if you edit a value and then change it back. After you switch targets in the SQL editor, late autocomplete suggestions from the previous target are discarded too.
- Long titles no longer cover search or window controls in a 900×560 window.

### Good to Know
- Editing existing keys, memory analysis, topology views, messaging and switching between databases within a SQL Server connection are planned for future releases.

## 0.14.0 — 2026-12-17
Switch between databases on a single PostgreSQL connection. In the results grid, you can select multiple rows and spot trailing spaces.

### What’s New
- Expand a PostgreSQL connection to see the databases on that server. Browse from connection to database to schema to object, or switch to another database. Foreign tables and partitioned indexes now appear in the list and search results.

![Two databases under one PostgreSQL connection in the sidebar](assets/v0140-multidb.webp)

- Check the current database in the toolbar, status bar or tab. When you switch databases, Tessera prevents edits in an earlier results grid from being saved to the wrong database.

### Improvements
- Choose [Add row] in the results grid to start typing in the first cell of the new row. Click a row number to select it, Ctrl-click (Cmd-click on Mac) to add nonadjacent rows, or Shift-click to select a range. You can copy, duplicate or delete the selected rows together. In the SQL editor, drag across line numbers to select multiple lines.
- Middle dots (·) mark leading and trailing spaces. A badge on the right also flags trailing spaces, like the seven in `'text       '`. When you edit a narrow cell, a wider single-line field opens over it so you can see the start of the value. Editing, filtering, copying and saving preserve trailing spaces.

![Multiple selected rows, a new row and visible spaces in the cell editor](assets/v0140-grid-ux.webp)

- We alternated between 0.13.0 and this version in five paired tests on one Windows PC using software rendering (WARP). When the grid first appeared after a 100,000-row query, full-screen redraws dropped from 200 out of 200 to 0 out of 200. The first update covered 53% less screen area on average.
- Across the five pairs, the median reduction in average CPU use was 34% when moving the pointer between grid rows, 40% when moving between connections, 26% when scrolling the object tree at 60 Hz, 25% when querying 100,000 rows and 19% when opening and closing Settings.

### Fixes
- Tessera no longer saves untouched blank rows by mistake or blocks editing when you click a row number again.
- PostgreSQL imports now proceed when you omit the schema name and PostgreSQL resolves the name to a regular table.

### Good to Know
- PostgreSQL is the first to support browsing multiple databases in one connection tree. SQL Server and other databases still use their existing connection methods.
- On a remote virtual desktop (VDI), performance depends on your network and how the desktop streams the screen. In the next version, we’ll work on reducing CPU use further when scrolling quickly through large results.

## 0.13.0 — 2026-12-15
Explore tables and their relationships in a new diagram view. Typing SQL and switching tabs are faster on Windows virtual desktops.

### What’s New
- In Oracle, PostgreSQL, MySQL and SQL Server, right-click a table and choose [View ERD]. You can also open a diagram for several selected tables or an entire schema. In large schemas, the most connected tables appear first.
- To see which customer placed an order, expand the orders table to show its immediate neighbors linked by foreign keys. Select a line to see the matching columns and the delete rule below the diagram. Follow the links one at a time to trace a path between tables.

![Table relationships with the foreign key between orders and customers selected](assets/v0130-erd.webp)

- Select the tables you need and choose [Export combined DDL] to export their definitions together. Choose [Copy Mermaid] to paste the current diagram into a document as Mermaid code.

### Improvements
- On Windows virtual desktops using software rendering (WARP), Tessera responds faster when you type SQL, click the sidebar, switch tabs or open and close Settings. For example, the median time to the first app response after selecting a connection fell from 25.0 ms to 15.3 ms.
- In five paired tests against 0.12.1 on one Windows PC, average CPU use fell by 56% when typing in an already modified query, 40% when expanding and collapsing sidebar groups and 88% when opening and closing Settings. Scrolling in the editor and results grid is also smoother on a 60 Hz display.

### Fixes
- The sidebar now reserves space for the scrollbar so object counts and estimated row counts stay visible even in long lists.

![Estimated row counts in the sidebar next to an order query and its results](assets/v0130-workspace.webp)

- Typing numbers in SQL no longer brings up unrelated suggestions. The text cursor reappears as soon as you close Settings and return to the editor.

### Good to Know
- On a remote virtual desktop (VDI), how fast the app feels depends on your network and how the desktop streams the screen. We’ll continue reducing CPU use when scrolling quickly through large results in future versions.

## 0.12.1 — 2026-12-14
On Windows, you can now resize the window from all eight directions. Tessera writes less to disk and wakes up less often during editing and idle time.

### Fixes
- On Windows, dragging the top-left, bottom-left or bottom-right corner or the left, right or bottom edge now resizes the window. All eight directions work. You can still click the top-right corner of the screen to close a maximized window, and the minimum size remains 900×560.

### Improvements
- Once query history reaches 1,000 entries, Tessera rewrites the full file every 200 queries, cutting full rewrites by 99.5%. The list and search still show only the latest 1,000 entries.
- Tessera now waits for update results instead of checking every 120 ms. Profile checks pause until you return to the window, and diagnostics run less often.
- While you type continuously, Tessera saves your session every 15 seconds instead of every 5. Closing the window to quit saves your session once. Unchanged settings no longer trigger a disk write.

## 0.12.0 — 2026-12-13
Review edits above the grid and let Tessera follow your system theme.

### What’s New
- Choose [Review changes] above the grid to compare values before you commit. [Add row] stays in the bottom right as you edit.

![Review changes above the results grid with two edited cells and a row marked for deletion](assets/v0120-workspace.webp)

- Under [Appearance], choose [System] to follow macOS or Windows, or select [Dark] or [Light] to keep one theme.

![Appearance settings with Dark, Light and System theme options](assets/v0120-settings.webp)

- Import now groups file selection, column mapping and load options into three sections. [Replace all rows] stands out, and a summary shows how rows, errors and commits will be handled.

### Improvements
- On macOS, frame requests stop when the screen is idle. In a 30-second test of the refresh loop, CPU use fell to about 1/444 of its previous level, with 0 B written to disk. Long SQL documents sync only the edits. On Windows with WARP, typing in a 200 KB query used 17% less CPU.
- Menus and lists highlight the selected row with a background and outline. Six dialogs align labels on the left and wrap controls in narrow windows. The Spotlight-style command palette lists available commands first and explains why others are unavailable.

### Fixes
- Scrolling large results no longer accumulates frame records in memory. Numeric headers line up with their values, integer keys appear without thousands separators, and SQL operators such as `>=` stay as typed.

### Good to Know
- After reconnecting, the first line reports how many uncommitted statements were lost. If the commit outcome is unknown, check the data before you retry. In the same Windows WARP test, scrolling the editor with the mouse wheel used about 12% more CPU.

Older releases (0.11.0 and earlier) are available in Korean in [CHANGELOG.md](CHANGELOG.md#0110--2026-12-13).
