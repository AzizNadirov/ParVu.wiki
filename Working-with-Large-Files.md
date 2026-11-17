# Working with Large Files

ParVu is built for files that don't fit comfortably in a spreadsheet: millions to hundreds of millions of rows, and many gigabytes.

## What makes it fast

- **Nothing is loaded up front.** Parquet, CSV and JSON files are read in place by DuckDB. Opening a 4 GB Parquet file takes seconds, and memory use stays in the hundreds of megabytes.
- **Only the visible page is fetched**, 500 rows by default.
- **Steps are lazy.** A filter or a formula is applied as you page, not to the whole file in advance.
- **Parquet is the fastest format.** It stores columns separately, so a chart or a statistic reads only the columns it needs. A CSV file must be read in full for most operations. To work with a big CSV file repeatedly, **Save As** Parquet once.
- **Excel files** are the exception: they are read into memory when they open.

## Long operations show progress

Some operations must read a whole column or the whole table:

- unique values
- column statistics
- charts
- colour scales
- search
- random samples
- export
- the Convert dialog's full count

On a big file these run **beside the table, not in front of it**:

- a progress bar shows how far they are, either in their dialog or in the status bar;
- **Stop** ends them at once;
- you can keep scrolling and paging while they work;
- starting the same kind of operation again (changing a chart setting, say) replaces the running one instead of queueing behind it.

![Unique values of a column](images/unique-values.png)

**Show Unique Values** reads the column piece by piece. The list fills in as values are found, and you can tick and apply them before the reading ends. A column with very many different values stops after the first 10,000 found, with a note. Search for a value, or use [Filter Rows](Transforming-Data#filter-rows) for an exact condition.

## Memory

- **Settings → General → Query memory limit** (1024 MB by default) caps DuckDB's working memory. Bigger sorts, joins and groupings use temporary files on disk above it (in `~/.cache/duckdb`), instead of more memory. Lower it on a machine with little RAM.
- Statistics on tables over 2 million rows **estimate** the distinct count (shown with ≈), so they need no more memory than a small table.
- **Copy Values as Tuple** takes at most 100,000 values.

## Things that are slow on big tables

- **Sorting** the whole table: each page needs the sort. Filter first when you can.
- **Search** reads rows from the top until it finds a match. It's quick when matches are common, and reads more of the file when they're rare.
- **Formulas with `PREV` or `NEXT`** read the whole table in order, so they're limited to 2,000,000 rows.
- **Cell edits on a CSV file**: after an edit, the row count is checked again by reading the file.

## The large-dataset warning

**Settings → Warnings** can ask for confirmation before slow operations, such as a chart or Describe All Columns, on tables over a row, cell or file-size limit.
