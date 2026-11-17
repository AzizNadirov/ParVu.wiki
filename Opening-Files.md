# Opening Files

## Supported formats

| Format | Extensions |
|---|---|
| Parquet | `.parquet`, `.pq` |
| CSV and TSV | `.csv`, `.tsv` |
| JSON | `.json`, `.jsonl`, `.ndjson` |
| Excel | `.xlsx`, `.xls` |

## Ways to open a file

- **Drag** one or more files onto the window.
- **File → Open** (`Ctrl+O`).
- **Paste a path** on the start screen and press Enter.
- Click a file under **Recent files** on the start screen.
- From a terminal: `parvu sales.parquet customers.csv`.
- From your file manager: **Open With → ParVu** (see [Installation](Installation#open-files-from-the-file-manager)).

Each file opens in its own **tab** at the bottom of the window. The tab's table is named after the file, so `sales 2024.csv` becomes `sales_2024`; that's the name you use in SQL. `Ctrl+N` opens another window with its own tabs.

## Big files

Parquet, CSV and JSON files are **not loaded into memory**: DuckDB reads them in place, and ParVu fetches only the page you're looking at. Files of many gigabytes open in seconds. Excel files are read into a table first, because they can't be read in place. See [Working with Large Files](Working-with-Large-Files).

## Excel workbooks with several sheets

A workbook opens on its **first visible sheet**. Next to the table name, above the editor, a **Sheet: … ▾** button lists every sheet of the workbook; hidden sheets are marked "(hidden)".

![The sheet menu of a workbook](images/excel-sheets.png)

Each sheet has its own menu:

- **Show in This Tab**: the tab switches to that sheet and starts afresh. If the tab has steps, edits or formulas, ParVu offers to open the sheet in a new tab instead.
- **Open in New Tab**: the sheet becomes its own table, named after the file and the sheet (`book_q2_2024`), so you can compare or [join](Transforming-Data#combine-and-calculate-operations-menu) sheets.
- **Rename…**, **Hide** / **Unhide**, **Duplicate**, **Move Left** / **Move Right**, **Delete**.

**Open All Sheets as Tabs** opens the rest at once.

Sheet changes work like cell edits: nothing changes in the file until you **save** (`Ctrl+S`). Until then the button has an orange outline, the workbook's tabs show the unsaved dot, and a deleted sheet can be brought back with **Restore deleted "…"** in the same menu. Some changes are refused: a sheet that is open in a tab can't be deleted, and a workbook always keeps at least one visible sheet. Sheet names follow Excel's rules: at most 31 characters, unique, and none of `[ ] : * ? / \`.

## Column types on open

When a file opens, ParVu looks at its text columns and gives them a better type when the values fit: dates (`2024-03-31`, `31.03.2024`), numbers (`1.234,56`), yes/no words, or JSON. The column header shows the type as an icon. If ParVu guessed wrong, right-click the header and choose **Read as**. ParVu remembers the choice for that file. See [Column Types](Column-Types).

## CSV files with unusual layouts

Some CSV files use a semicolon, have title lines above the table, write decimal commas, or use an old encoding. Open them with **File → Open with Options…**:

- **Delimiter**: comma, semicolon, tab, pipe, or any character.
- **Header**: whether the first row holds the column names.
- **Skip lines** above the table.
- **Decimal separator**: `.` or `,`.
- **Encoding**, such as Windows-1251.

The dialog previews the first rows as you change the options. ParVu remembers them for that file, so it opens the same way next time.

## What is remembered per file

As long as a file hasn't changed since (same size and modification time), ParVu brings back, when you open it again:

- the **Read as** types you chose for its columns;
- the **Open with Options** settings;
- its **formula columns** (see [Formulas](Formulas)).

For an Excel workbook, these are remembered per sheet. They are kept in `~/.ParVu/column_types.json`.
