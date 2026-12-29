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
  Latest version <b>v0.23.0</b> · 2026-12-30 · <a href="CHANGELOG.en.md">Changelog</a> · <a href="https://github.com/smparkuntitle/tessera-releases/releases">All releases</a>
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.23.0/Tessera-macOS-0.23.0.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-macos-dark-en.svg"><img src="assets/download-macos-en.svg" width="272" height="56" alt="Download for macOS"></picture></a><br>
      <sub>For Macs with Apple silicon (M1 or later)</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.23.0/Tessera-Windows-setup-0.23.0.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/download-windows-dark-en.svg"><img src="assets/download-windows-en.svg" width="272" height="56" alt="Download for Windows"></picture></a><br>
      <sub><a href="https://github.com/smparkuntitle/tessera-releases/releases/download/v0.23.0/Tessera-Windows-offline-setup-0.23.0.exe">Download the offline installer</a></sub>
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
- Compare schemas and export DDL for SQL*Plus, sqlcmd or the Tessera editor. CSV, TSV and XLSX imports read files in the background, and you can cancel a read in progress. CSV, TSV, INSERT and JSON exports are faster when you have reordered or hidden columns. CSV and TSV exports are also faster with saved edits.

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

## What’s new in v0.23.0

Narrow windows and 130% text scaling now have cleaner layouts, contrast and keyboard controls. Large binary (`BLOB`) previews, the hex viewer and Redis/Valkey binary drafts are also faster.

<details>
<summary>View changes</summary>

**Improvements**
- On narrow windows or at 130% scale, the English sidebar keeps [New folder] and [Add connection] visible, and you can operate the sort menu and buttons with `Tab`, `Enter` and `Space`. The results toolbar wraps into two rows so the first row stays visible in the default layout, and result comparison folds options on narrow windows.
- The cell editor, edit review and hex viewer dialogs now keep their header and footer actions fixed while the body scrolls. At enlarged scales, we fixed overlapping hints in object search, clipped actions in schema diff and ERD, hidden delimiter and ISO options in export, and comment hints and default examples in table structure.
- For newly calculated column widths at larger scales, result headers now show primary key and filtered column names ahead of type labels, and the disabled [Compare] button has higher contrast. Multi-cell selections outline the outer range while distinguishing the active cell and right-click target, and danger or transaction dialogs focus [Cancel] initially.
- For large binary (`BLOB`) cells in the results grid, Tessera now formats only the prefix needed for the 500-character preview. In synthetic tests on Apple M1 Pro, 1 MiB first-frame display dropped from 35.0 ms to 0.25 ms (about 99% less) and scrolling 64 KiB rows dropped from 49.3 ms to 1.54 ms (about 97% less). Copy and search still use the full value.
- The cell viewer now writes hex dumps into one buffer and streamlines plain ASCII line widths. In synthetic tests on Apple M1 Pro, opening a 64 KiB hex view dropped from 3.35 ms to 0.38 ms (about 89% less), and reflowing lines for the same formatted text took about 81% less time.
- In the Redis and Valkey editor, Tessera now writes lowercase hex into one buffer and reuses validated UTF-8 text. In synthetic tests on Apple M1 Pro, loading a 1 MiB binary draft dropped from 33.3 ms to 2.53 ms (about 92% less), and loading a 64 KiB UTF-8 draft took about 19% less time.

**Good to Know**
- Scrolling large binary (`BLOB`) results while search is active still inspects full values and can take longer. The timings above come from macOS single-operation tests excluding server round trips and final display presentation.
- Because danger and transaction confirmation dialogs focus [Cancel] initially, `Enter` and `Space` cancel on key release. `Esc` still cancels on key press; to run an action from the keyboard, press `Tab` to move to the action button first.

</details>

[Changelog](CHANGELOG.en.md)

## Installation and updates

Tessera checks the official release repository for new versions. When you choose to update, Tessera downloads the file and verifies its signature. Once verification finishes, click **[Restart to apply]**. Your operating system checks publisher identity separately and may show a warning on first install. Confirm that you downloaded the file from the official links above before proceeding.

<details>
<summary>First launch on <b>macOS</b></summary>

1. Open `Tessera-macOS-0.23.0.dmg` and drag Tessera to Applications.
2. If Gatekeeper says it can’t verify the developer when you open the app, click **Done**.
3. In **System Settings › Privacy & Security**, click **Open Anyway**, then **Open**.

</details>

<details>
<summary>Installation on <b>Windows</b></summary>

1. If Edge warns you about the download, select **⋯ › Keep › Keep anyway**.
2. Run `Tessera-Windows-setup-0.23.0.exe`. You don’t need administrator privileges.
3. If SmartScreen displays “Windows protected your PC”, select **More info › Run anyway**.
4. For an offline PC, transfer and run `Tessera-Windows-offline-setup-0.23.0.exe`. To update, run the offline installer for the new version.

</details>

## Supported environments

<table>
  <tr><td><b>Databases</b></td><td>Oracle 11.2+ · PostgreSQL · MySQL/MariaDB · SQL Server · SQLite 3.55.0 (built in) · ClickHouse · Redis · Valkey · Memcached</td></tr>
  <tr><td><b>Operating systems</b></td><td>macOS (Apple silicon) · Windows 10·11 (64-bit)</td></tr>
  <tr><td><b>Interface languages</b></td><td>Korean · English</td></tr>
</table>
