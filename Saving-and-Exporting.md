# Saving and Exporting

Nothing you do in ParVu changes the file on disk until you save. A dot on the tab means there are unsaved changes, and ParVu asks before closing a window or tab that has them.

## Save

**File → Save** (`Ctrl+S`) writes the table as you see it back into the **same file**, in its own format: cell edits, applied steps, and the values of formula columns.

### Excel workbooks

Saving a workbook writes **every sheet**: the one the tab shows, as you see it, and all the others with their stored values. Sheet names, order and hidden sheets are kept, along with your sheet changes (renamed, hidden, duplicated, moved or deleted sheets; see [Opening Files](Opening-Files#excel-workbooks-with-several-sheets)).

ParVu writes **values only**. Cell formatting, Excel formulas, charts and pivot tables in the workbook are not kept. The first time you save over a workbook, ParVu says so and offers **Save As a Copy…**, which leaves the original untouched.

Old `.xls` files can be read but not written. Use **Save As** and choose `.xlsx`.

## Save As

**File → Save As** (`Ctrl+Shift+S`) writes a **new file**. Pick the format with the file extension: Parquet, CSV, JSON or Excel.

A tab made by a table operation (Group By, Pivot, Join…) isn't a file yet, so `Ctrl+S` opens Save As for it. After saving, it's an ordinary file tab.

## Export

**File → Export Results…** (`Ctrl+E`) writes the current result with options:

- **Format**: CSV, TSV, Parquet, JSON (an array), JSON Lines or Excel.
- **Columns and types**: tick the columns to include and, if needed, change a column's type on the way out ("Export as").
- **Dates and times**: a format pattern such as `%d.%m.%Y` for date and timestamp columns (leave empty for `2024-12-31`).
- **CSV**: delimiter (comma, semicolon, tab, pipe), header row, and quoting (every value, text values, or never).
- **Parquet**: compression (for example Snappy or Zstd).
- **JSON**: an array, or one object per line (JSON Lines).

Export runs in the background with a progress bar and a **Cancel** button, so even very large results can be written while you keep working. Unsaved cell edits are included.

## Copy instead of saving

For a few rows, copying is quicker:

- `Ctrl+C` copies the selected cells as tab-separated text, ready for Excel or Google Sheets.
- Right-click → **Copy as CSV**, **Copy as Markdown**, or **Copy with headers**.
- Right-click a header → **Copy Values as Tuple** copies the column as `(1, 2, 3)` or `('a', 'b')`, for pasting into code. For a big table you choose the current page, the first N rows or a random sample (up to 100,000 values).
