[한국어](README.md) · **English**

<p align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="Tessera logo">
</p>

<h1 align="center">Tessera</h1>

<p align="center">
  <b>One native desktop client for databases and in-memory stores</b><br>
  Oracle 11.2+ · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite 3.55.0 (built in) · ClickHouse · Redis · Valkey · Memcached
</p>

<p align="center">
  Latest version <b>v0.21.0</b> · 2026-12-27 · <a href="CHANGELOG.en.md">Changelog</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">All releases</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.21.0/Tessera-macOS-0.21.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark-en.svg"><img src="assets/download-macos-en.svg" width="272" height="56" alt="Download for macOS"></picture></a><br>
      <sub>For Macs with Apple silicon (M1 or later)</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.21.0/Tessera-Windows-setup-0.21.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark-en.svg"><img src="assets/download-windows-en.svg" width="272" height="56" alt="Download for Windows"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.21.0/Tessera-Windows-offline-setup-0.21.0.exe">Download the offline installer</a></sub>
    </td>
  </tr>
</table>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/preview-dark.webp">
    <img src="assets/preview-light.webp" width="880" alt="Connection list, SQL editor and order query results">
  </picture><br>
  <sub>Choose a connection, run SQL and inspect the results in the same window.</sub>
</p>

## Features

### Production safeguards

- Tessera marks production connections in red and blocks writes on read-only connections. Expand the full SQL, including comments, before confirming a change. For an `UPDATE` or `DELETE` without a `WHERE` clause, you can count affected rows on demand.
- Tessera masks credentials in query history and error notifications. You can guard against spreadsheet formulas in CSV and TSV exports. Automatic updates verify the download signature before installation.

### Faster queries and detailed timings

- PostgreSQL queries with a display row limit and no bind variables use fewer server round trips. Click [Total] below the results to see [Query] and [Render] times separately, with no extra server request.
- You can request cancellation of a running `EXPLAIN` or `EXPLAIN ANALYZE`. The built-in SQLite 3.55.0 runs in defensive mode.

### Edit, compare and move data

- Edit multiline text and raw JSON in the cell viewer or row details form. Right-click a cell to exclude a value or NULLs, or copy selected values as a SQL `IN` list.
- Edit cells in the results grid and review your changes. [Copy SQL] uses the dialect of the connected database. [Compare] includes saved edits even before you refresh.
- Compare schemas and export DDL for SQL*Plus, sqlcmd or the Tessera editor. CSV, TSV and XLSX imports read files in the background, and you can cancel a read in progress. CSV and TSV exports are faster even when you have reordered or hidden columns or saved edits.

### In-memory workbench

- Browse Redis and Valkey keys and inspect large and hot keys. Look up Memcached entries by exact key and check memory usage by slab.
- Switch between the command console and live monitoring in the same tab. In production or when the environment is unknown, Tessera automatically masks searches and key names in hot keys and memory analysis.

<details>
<summary><b>More screenshots</b> · Editing results, analyzing memory and confirming changes</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/preview-edit-dark.webp">
    <img src="assets/preview-edit-light.webp" width="880" alt="Edited cells and rows marked for deletion in the results grid">
  </picture><br>
  <sub>Review changed cells and rows marked for deletion before saving.</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/v0200-kv-timing-ux.webp">
    <img src="assets/v0200-kv-timing-ux-light.webp" width="880" alt="Large keys in Memory analysis with timing details in the footer">
  </picture><br>
  <sub>Inspect large keys and see how much time went into the engine response and rendering.</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/v0201-change-confirm.webp">
    <img src="assets/v0201-change-confirm-light.webp" width="880" alt="Expanded SQL and comments in a production change confirmation dialog">
  </picture><br>
  <sub>Check comments and conditions omitted from the summary before you run the statement.</sub>
</p>

</details>

## What’s new in v0.21.0

Edit multiline text and raw JSON, find tables by column name and reopen closed SQL tabs. You can also compare results and import and export data faster.

<details>
<summary>View changes</summary>

**What’s New**
- Edit multiline text and raw JSON in the cell viewer or row details form. Click [Apply], then review your changes before saving.
- Press `F12` or right-click a table or view in the SQL editor to open it; if you name another SQL Server database, Tessera won’t open a table of the same name in the current one. In object search, switch to [Column name] and choose [View data]. For SQLite, Tessera skips broken views. Neither feature is available for ClickHouse.
- Right-click a cell to filter results locally with [Exclude this value], [Show only NULLs] or [Exclude NULLs]. Excluding a value also hides NULLs. You can copy selected values as a SQL `IN` list in your database’s dialect.
- Press `⌘⇧T` or `Ctrl+Shift+T`, or choose [Reopen Closed Tab] in the command palette. Tessera keeps up to 10 recent SQL tabs in memory, with an 8 MiB limit on their combined SQL, and reopens the most recent one first. If the profile’s database engine changed, the tab opens disconnected.
- Choose Korean or English at the top of the changelog in About to switch the language of the notes without changing the app language.

**Improvements**
- CSV and TSV exports write row values directly without cloning them, reducing memory allocations. Export times fell by about 48–59% with reordered or hidden columns and 9–22% with saved edits in the original column order.
- When comparing results while ignoring case and leading or trailing spaces, Tessera converts and hashes text keys less often. Comparing 100,000 rows took about 54–58% less time with text keys and 37% less with mixed keys.
- Tessera builds the tab list once per redraw and reuses the group index. With 200 tabs open, switching tabs and sorting the menu took about 54–55% less time.
- Imports now use an index to find duplicate Upsert keys and copy ordinary CSV data in spans. For 100,000 rows, duplicate checks took about 92–98% less time and CSV preparation about 80% less. These figures cover local preparation only. Leave [Batch (rows)] blank for the default. For PostgreSQL, Tessera adjusts it to the column count, up to 1,000 rows, or 500 when skipping errors. Importing 100,000 rows into a three-column table took about half as many round trips and 28–43% less time with 0–20 ms of added latency.
- For Oracle, Tessera groups foreign key lookups by owner and prefetches results for narrow queries. With a warm cache and 20–50 ms of added latency per round trip, individual detail queries for tables with many foreign keys or `NOT NULL` constraints took about 42–50% less time. At low latency, full details can take longer than before. The first switch to full details after a shared pool flush can also take longer.

**Fixes**
- When you copy or export one result as `INSERT` statements, Tessera preserves backslashes in MySQL. For PostgreSQL, it escapes backslashes and uses `decode` for binary values. In SQL copied from MySQL edits, `WHERE` keys containing backslashes use hexadecimal literals to avoid collation errors.
- Query history now masks string arguments to MySQL `AES_ENCRYPT` and `AES_DECRYPT` while preserving similarly named identifiers outside those calls.
- For PostgreSQL, Tessera now uses one conversion path for Boolean bind values. Local filters distinguish integers above `2^53` and match timestamps with fractional seconds, `NaN` and infinities by their displayed values.

**Good to Know**
- Closed SQL tabs stay in memory only, up to 10 tabs and 8 MiB of SQL in total. The oldest tabs drop off first, and quitting clears the list.
- After an Oracle shared pool flush, expanding a table and switching to full details can take longer while the server parses each statement for the first time. This is a one-time cost per statement.
- [Filter by this value] compares timestamps to the second as displayed. This can take longer on 100,000 rows. Tessera runs the filter in the background above 20,000 rows.
- For MySQL `AES_ENCRYPT` and `AES_DECRYPT`, history masks literals inside the parentheses along with the key. The SQL sent to the server is unchanged.

</details>

[Changelog](CHANGELOG.en.md)

## Installation and updates

Tessera checks the official release repository for new versions. When you choose to update, Tessera downloads the file and verifies its signature. Once verification finishes, click **[Restart to apply]**. Your operating system checks publisher identity separately and may show a warning on first install. Confirm that you downloaded the file from the official links above before proceeding.

<details>
<summary>First launch on <b>macOS</b></summary>

1. Open `Tessera-macOS-0.21.0.dmg` and drag Tessera to Applications.
2. If Gatekeeper says it can’t verify the developer when you open the app, click **Done**.
3. In **System Settings › Privacy & Security**, click **Open Anyway**, then **Open**.

</details>

<details>
<summary>Installation on <b>Windows</b></summary>

1. If Edge warns you about the download, select **⋯ › Keep › Keep anyway**.
2. Run `Tessera-Windows-setup-0.21.0.exe`. You don’t need administrator privileges.
3. If SmartScreen displays “Windows protected your PC”, select **More info › Run anyway**.
4. For an offline PC, transfer and run `Tessera-Windows-offline-setup-0.21.0.exe`. To update, run the offline installer for the new version.

</details>

## Supported environments

<table>
  <tr><td><b>Databases</b></td><td>Oracle 11.2+ · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite 3.55.0 (built in) · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>Operating systems</b></td><td>macOS (Apple silicon) · Windows 10·11 (64-bit)</td></tr>
  <tr><td><b>Interface languages</b></td><td>Korean · English</td></tr>
</table>
