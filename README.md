# SQL HawkEye

Version history, audit trail, visual diff UI, schema compare, and query console for SQL Server stored procedures, tables, views, functions, and triggers.

---

## Download (Windows)

**[Download `sql-hawkeye.exe` (Latest Release)](https://github.com/vibebyparth/sql-hawkeye-releases/releases/latest/download/sql-hawkeye.exe)**

> No Node.js, Docker, or installation required. Single standalone executable (~101 MB).

### Quick Start
1. Download `sql-hawkeye.exe` from the link above (or from [Releases](https://github.com/vibebyparth/sql-hawkeye-releases/releases)).
2. Double-click `sql-hawkeye.exe` — it starts the local server and opens **http://localhost:4000** in your browser.
3. Enter your SQL Server host, port, username, and password in the connection dialog (saved locally to `~/.sql-hawkeye.env` for future runs).
4. Pick a database and click **Enable DDL Tracking** if `audit.DdlHistory` is not set up yet.
5. Keep the console window open while using the app.

---

## Highlights

- **Visual Diff Engine**: Word-level intra-line highlighting, side-by-side or unified split view, changes-only context folding, and whitespace toggle.
- **DDL History & Objects**: Browse database objects, revision timelines, and compare any two versions side by side.
- **Activity Feed**: Global change feed with author, object type, date range, and text filters.
- **SQL Query Console & Schema Explorer**: Run queries, inspect table/procedure metadata, and analyze stored procedure dependencies.
- **Schema Compare**: Compare Prod vs DEV/QA scripts, review diffs, and generate sync scripts.
- **Themes**: Dark Mode (Masala Chai) and Light Mode (Cutting Chai).

---

## Screenshots

<table>
  <tr>
    <td width="50%">
      <strong>Database Selector</strong><br/>
      <img src="docs/screenshots/database-selector.png" alt="Database Selector" />
    </td>
    <td width="50%">
      <strong>DDL History & Objects</strong><br/>
      <img src="docs/screenshots/ddl-diff.png" alt="DDL History" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>Activity Feed (Dark Mode — Masala Chai)</strong><br/>
      <img src="docs/screenshots/activity-feed-dark.png" alt="Activity Feed Dark Mode" />
    </td>
    <td width="50%">
      <strong>SQL Query Console</strong><br/>
      <img src="docs/screenshots/query-console.png" alt="SQL Query Console" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>Prod → DEV/QA Schema Compare</strong><br/>
      <img src="docs/screenshots/schema-compare.png" alt="Schema Compare" />
    </td>
    <td width="50%">
      <strong>Schema Compare Diff & Sync</strong><br/>
      <img src="docs/screenshots/schema-compare-diff.png" alt="Schema Compare Diff" />
    </td>
  </tr>
</table>
