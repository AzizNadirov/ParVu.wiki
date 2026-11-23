# ParVu

**ParVu** is a desktop app for looking at, querying and editing data files: **Parquet**, **CSV**, **JSON** and **Excel**. It runs on Linux and Windows, opens files of many gigabytes without loading them into memory, and lets you work the way you prefer: with SQL, with menus and dialogs, with spreadsheet-style formulas, or by asking an AI.

![ParVu with a sales table open](images/main-window.png)

## What you can do

- **Open Excel workbooks with several sheets**, switch between them or open them side by side, and rename, hide, reorder or delete sheets.
- **Open big files fast.** Parquet, CSV and JSON are read in place by [DuckDB](https://duckdb.org); only the page you look at is loaded.
- **Query with SQL**, or add columns with ParVu's [expression language](Querying-with-SQL-and-Expressions).
- **Filter, group, pivot, join** and more from the **Rows**, **Column** and **Table** menus. Row and column changes are steps you can undo; group by, pivot and join open their result in a new tab.
- **Change only some rows**: replace, fill or set a value where a condition holds, like pandas `df.loc[…]`.
- **Write formulas** like in Excel: `= [price] / SUM([price])` stays live as you edit cells, and about 100 [Excel functions](Excel-Functions) work under their own names.
- **Edit and fill cells**, drag a series, and save back to the file.
- **Chart** a column in two clicks, even on a hundred million rows.
- **Ask an AI** about your table, with your own API key or your Claude subscription. Every change it proposes waits for your approval.

## Guide

| Start here | Work with data | Go further |
|---|---|---|
| [Installation](Installation) | [Querying with SQL and Expressions](Querying-with-SQL-and-Expressions) | [Charts and Conditional Formatting](Charts-and-Conditional-Formatting) |
| [Opening Files](Opening-Files) | [Transforming Data](Transforming-Data) | [AI Assistant and AI Clients](AI-Assistant-and-AI-Clients) |
| [Browsing the Table](Browsing-the-Table) | [Column Types](Column-Types) | [Working with Large Files](Working-with-Large-Files) |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | [Formulas](Formulas) | [Settings, Themes and Languages](Settings-Themes-and-Languages) |
| [Troubleshooting](Troubleshooting) | [Editing and Filling Cells](Editing-and-Filling-Cells) | [Saving and Exporting](Saving-and-Exporting) |
| | [Excel Functions](Excel-Functions) | |

The [expression language reference](https://github.com/AzizNadirov/ParVu/blob/main/docs/DSL.md) lists every function.

## Getting help

- Something doesn't work? See [Troubleshooting](Troubleshooting), then [open an issue](https://github.com/AzizNadirov/ParVu/issues).
- New versions are on the [Releases page](https://github.com/AzizNadirov/ParVu/releases); see [Installation → Upgrading](Installation#upgrading) for how each install method updates.
