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
  Latest version <b>v0.20.1</b> · 2026-12-26 · <a href="CHANGELOG.en.md">Changelog</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">All releases</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.20.1/Tessera-macOS-0.20.1.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark-en.svg"><img src="assets/download-macos-en.svg" width="272" height="56" alt="Download for macOS"></picture></a><br>
      <sub>For Macs with Apple silicon (M1 or later)</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.20.1/Tessera-Windows-setup-0.20.1.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark-en.svg"><img src="assets/download-windows-en.svg" width="272" height="56" alt="Download for Windows"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.20.1/Tessera-Windows-offline-setup-0.20.1.exe">Download the offline installer</a></sub>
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

- Edit cells in the results grid and review your changes. [Copy SQL] uses the dialect of the connected database. [Compare] includes saved edits even before you refresh.
- Compare schemas and export DDL for SQL*Plus, sqlcmd or the Tessera editor. CSV, TSV and XLSX imports read files in the background, and you can cancel a read in progress. Results with saved edits export faster if you haven’t moved or hidden any columns.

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

## What’s new in v0.20.1

This release strengthens safeguards for connections and file handling. Read-only checks and MySQL certificate verification are stricter, and you can expand the full SQL before running change statements. You can also guard against spreadsheet formulas when exporting to CSV or TSV. We cut repeated work in PostgreSQL queries and imports, and in copying and exporting results with saved edits.

<details>
<summary>View changes</summary>

**What’s New**
- You can turn on [Guard against spreadsheet formulas] when exporting results or a table to CSV or TSV. It adds a single quote (`'`) before cells that a spreadsheet may read as formulas, so those cells will differ from the original values. The option is off by default. If you export with it off, or copy results as CSV or TSV, Tessera tells you how many cells are affected.
- In the confirmation dialog for change statements, click [Show full SQL] to see everything the summary leaves out, including comments. Click [Hide full SQL] to return to the summary. The summary now skips leading comments and shows the first line that will actually run.

**Improvements**
- We removed the long explanations from the [Total] time details in the SQL results footer and from the timing tooltip on in-memory screens. Both are now sized to fit their contents.
- For PostgreSQL queries with a display row limit and no bind variables, Tessera now makes fewer round trips to the server. Large imports prepare the same `INSERT` statement once and reuse it.
- When the Oracle server has nothing cached, expanding a table in the sidebar for the first time now loads its columns and keys faster. After that, tables with many foreign keys or `NOT NULL` constraints can take longer to expand than before.
- The import dialog now reads files in the background. If you close it or choose another file, Tessera stops the read in progress. It also parses an XLSX workbook only once for the initial check.
- Copying results that contain saved edits you haven’t refreshed yet is now faster. If you haven’t moved or hidden any columns, exporting them is faster too and allocates less memory, because Tessera no longer clones the values of unedited rows.
- Before you refresh a result with saved edits, Tessera now converts the saved values to the column’s data type and includes them in [Compare]. For SQLite and ClickHouse, it leaves the types of saved values unchanged.

**Fixes**
- We closed gaps where a read-only connection could mistake a write for a query. Checks are now stricter for Unicode identifiers in PostgreSQL, executable comments in MariaDB, and `EXPLAIN` in Oracle and SQL Server.
- When you specify a CA certificate file for MySQL, both [Verify CA] (`verify-ca`) and `verify-full` now trust only that CA. Local MySQL connections stay on TCP instead of switching to the Unix socket reported by the server.
- We updated the bundled SQLite to `3.55.0` and turned on its defensive mode (`DEFENSIVE`). We also fixed cases where reading excessively nested JSON or SQLite views could crash the app.
- When you change or remove a column default in SQL Server, Tessera now correctly quotes existing constraint names that contain special characters. Dumps for SQL*Plus and sqlcmd also quote names and text for each CLI, and SQL*Plus dumps split long text across lines.
- [Copy SQL] in the results editor now writes values as literals suited to your database. It no longer mistakes characters such as `?` or `$1` inside names or strings for bind placeholders.
- We added limits on how much an import can read into memory. For XLSX, the uncompressed total of everything except the sheets can be up to 512 MiB. For CSV, a single record can be up to 64 MiB.
- In production or when the environment is unknown, in-memory screens mask search text and hide key names in hot keys and memory analysis. Keys with names containing `pwd`, `credential` or `private_key` are now treated as sensitive and masked too.
- We expanded the masking of passwords and other credentials in query history and error notifications. Updates are requested only from the official release repository, and Tessera checks again just before installation that the file is the one whose signature was verified.

**Good to Know**
- To use `verify-ca` with MySQL, you must specify a CA certificate file. To use the built-in public roots, choose `verify-full` and clear the CA file field—when a CA file is set, even `verify-full` trusts only the CAs in that file.
- Tessera connects to local MySQL over TCP (`127.0.0.1`) and no longer switches to a Unix socket automatically. If your server accepts only socket connections, enable TCP.
- With SQLite `3.55.0` and defensive mode, Tessera can’t open SQLite files that contain a view with an expression depth over 1,000. The file itself is left unchanged.
- When you export for SQL*Plus or sqlcmd, Tessera skips tables whose names contain control characters or whose definitions can’t run safely in the CLI. To export those tables too, change the target to [Tessera editor].
- XLSX files can’t be opened if everything except the sheets adds up to more than 512 MiB uncompressed. If a CSV file has a record larger than 64 MiB, Tessera stops there and reports the row number.
- For MySQL, Tessera now rejects connection init SQL whose string literals contain a backslash (`\`), and refuses to request an execution plan for SQL that could be parsed as multiple statements depending on server settings.

</details>

[Changelog](CHANGELOG.en.md)

## Installation and updates

Tessera checks the official release repository for new versions. When you choose to update, Tessera downloads the file and verifies its signature. Once verification finishes, click **[Restart to apply]**. Your operating system checks publisher identity separately and may show a warning on first install. Confirm that you downloaded the file from the official links above before proceeding.

<details>
<summary>First launch on <b>macOS</b></summary>

1. Open `Tessera-macOS-0.20.1.dmg` and drag Tessera to Applications.
2. If Gatekeeper says it can’t verify the developer when you open the app, click **Done**.
3. In **System Settings › Privacy & Security**, click **Open Anyway**, then **Open**.

</details>

<details>
<summary>Installation on <b>Windows</b></summary>

1. If Edge warns you about the download, select **⋯ › Keep › Keep anyway**.
2. Run `Tessera-Windows-setup-0.20.1.exe`. You don’t need administrator privileges.
3. If SmartScreen displays “Windows protected your PC”, select **More info › Run anyway**.
4. For an offline PC, transfer and run `Tessera-Windows-offline-setup-0.20.1.exe`. To update, run the offline installer for the new version.

</details>

## Supported environments

<table>
  <tr><td><b>Databases</b></td><td>Oracle 11.2+ · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite 3.55.0 (built in) · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>Operating systems</b></td><td>macOS (Apple silicon) · Windows 10·11 (64-bit)</td></tr>
  <tr><td><b>Interface languages</b></td><td>Korean · English</td></tr>
</table>
