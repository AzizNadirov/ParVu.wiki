# Browsing the Table

![The main window](images/main-window.png)

From top to bottom, the window has:

1. **The query panel**: one line with the table's name and the quick buttons (Table Info, Filter, Group by, Chart, Formula, Join, Append). Click the arrow by its title to open the editor for SQL or expressions (see [Querying with SQL and Expressions](Querying-with-SQL-and-Expressions)).
2. **Applied Steps**: everything you did to the table, in order; **Undo** reverts the last one. It starts collapsed; click it to open.
3. **The formula bar** (*fx*), only while you write a formula (see [Formulas](Formulas)).
4. **The table**.
5. **Pages**, **tabs** and the **status bar**.

ParVu remembers which panels you open or hide.

## Pages

The table shows one page at a time: 500 rows by default, which you can change in **Settings → General → Rows Per Page**. Use **Previous**, **Next**, the first and last page buttons, or type a page number and press Enter. The row numbers on the left count from the start of the table, not the page.

## Columns

- **Click a header** to sort by that column; click again to reverse. While you write a formula, a click inserts the column into the formula instead.
- **Right-click a header** for everything you can do with the column, in groups: sort and filter at the top, then **Column** (rename, duplicate, remove), **Type**, the type's own functions (**Text**, **Dates**, **JSON**…), **Transform**, **Clean**, **Analyze**, **New Table from This Column** and **Display** (freeze, formatting). The menu shows only what fits the column's type. See [Transforming Data](Transforming-Data).
- **Drag the edge of a header** to resize the column; ParVu remembers the width.
- **Freeze Columns up to Here** in the column menu keeps the columns up to that one in place while you scroll sideways; **View → Unfreeze Columns** releases them.
- **Shift + mouse wheel** scrolls sideways.

![The column menu of a date column, with the Clean group open](images/column-menu.png)

The icon in each header shows the column's type: `123` whole numbers, `.00` decimals, `abc` text, a calendar for dates, a clock for times, a switch for yes/no, `{}` for JSON, and *fx* for formula columns.

## Cells

- Click a cell to select it; **Shift+click** or drag to select a block.
- `Ctrl+C` copies the selection as tab-separated text, ready to paste into a spreadsheet. **Right-click** a cell for more: copy as CSV, as Markdown, or with headers; filter by this value; fill; set to NULL.
- **Double-click** or type to edit a cell, as long as no transform is applied (see [Editing and Filling Cells](Editing-and-Filling-Cells)).

## Search

`Ctrl+F` opens the search panel. It finds matches **in every row**, not only the visible page, and jumps to the right page and cell. Choose one column or all of them, and tick **Match case**, **Whole cell** or **Regex** as needed. `F3` and `Shift+F3` go to the next and previous match.

## A quick look at a column

Right-click a header and choose:

- **Show Unique Values…**: the column's distinct values, with a search box. Tick some and press **Apply Filter** to keep only those rows. On a big file the list fills in while the column is read, and you can use it, or press **Stop**, before it finishes.
- **Value Counts…**: how often each value occurs.
- **Column Statistics…**: rows, empty values, distinct values, minimum, maximum, mean and standard deviation. On tables over 2 million rows the distinct count is an estimate, marked with ≈.

## Table Info

The **Table Info** button shows the file's path, format, size, row count and every column with its type and, for formula columns, its formula.
