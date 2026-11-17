# Transforming Data

You don't need SQL to reshape a table. The menus say what an operation touches:

| Menu | What it changes | Where the result goes |
|---|---|---|
| **Rows** | which rows there are, and their order | this tab, as a [step](Querying-with-SQL-and-Expressions#applied-steps-undo-and-reset) you can undo with `Ctrl+Z` |
| **Column** | a column: a new one, or a changed one | this tab, as a step |
| **Table** | the whole table: grouped, pivoted, joined… | **a new tab**; the table you ran it on stays as it was |

The most used ones also have buttons next to the query panel: **Table Info**, **Filter**, **Group by**, **Chart**, **Formula**, **Join** and **Append**. Right-clicking a column header opens the column's menu, with that column already chosen. The file on disk changes only when you save.

## Conditions

Filtering, **Only rows where…** and **Set Value** all use the same condition rows: a column, an operator and a value. Choose whether rows must match **all** of them (AND) or **any** (OR).

![Filter Rows: a text condition suggesting the column's values, a number field, and a yes/no choice](images/filter-dialog.png)

The conditions follow the column's type:

| Column | Operators | Value box |
|---|---|---|
| Numbers | =, ≠, >, ≥, <, ≤, between, in a list, empty / not empty | a number field |
| Dates, timestamps, times | the same | a date picker, date and time, or time |
| Yes/no | =, ≠, empty / not empty | yes or no |
| Text | =, ≠, contains, starts or ends with, matches a regular expression, in a list, empty, blank | text, with the column's most frequent values suggested |

Text comparisons ignore case unless you tick **Aa**. A list (`in`) is written with commas: `North, South`. Suggestions come from the first 200,000 rows, so they appear quickly on any file.

## Rows menu

| Operation | What it does |
|---|---|
| **Filter Rows** (`Ctrl+Shift+L`) | Keep the rows that match the conditions. |
| **Sort** | Sort by several columns, each ascending or descending. A header click sorts by one column. |
| **First, Last or Random Rows** | Keep the first or last N rows, or a random sample. |
| **Drop Duplicates…** | Compare the columns you tick (all of them by default) and keep the **first** or **last** row of each group of duplicates, or **none**: every row that has a duplicate goes (pandas `keep=False`). |
| **Mark Duplicates…** | Add a yes/no column instead of dropping: every repeat after the first, every repeat before the last, or every duplicated row. Like pandas `duplicated()`. |
| **Drop Rows with Empty Values** | Remove rows where a column is empty, or holds a placeholder such as `-1` or `N/A`. |

Quicker ways to filter:
- right-click a cell → **Filter by this value**;
- right-click a header → **Analyze → Unique Values…**, tick values, **Apply Filter**;
- for dates, the column menu's **Filter dates ▸** (last 7 days, this month, year to date…).

## Column menu

The **Column** menu in the menu bar acts on the selected cell's column; its first line names it. Right-clicking a header shows the same groups, plus sorting and filtering at the top, **New Table from This Column** and **Display** (freeze, conditional formatting).

| Group | Operations |
|---|---|
| **New Formula Column** | A live column computed from each row. See [Formulas](Formulas). |
| **Column** | Rename, duplicate, remove, copy the name. |
| **Type** (`dt`) | Read as, Convert…, change type. See [Column Types](Column-Types). |
| **Text ▸ Extract ▸ / Dates ▸ / JSON ▸** | Functions for the column's type (below). |
| **Transform** | Split Column, Merge Columns, Bin Values, Running Totals, Ranks and Rolling, Math Operation. |
| **Clean** | **Set Value…**, Replace Values…, Fill Missing Values…, Drop / Mark Duplicates…, Drop Rows with Empty Values. |
| **Analyze** | Unique values, statistics, a chart, copy the values. |

**Running Totals, Ranks and Rolling**: cumulative sum, minimum, maximum, mean or count; previous or next value, difference and percent change; rank (five ways to break ties); rolling mean, sum, minimum, maximum or standard deviation over N rows. Overall, or within groups.

### Column functions

- **Text ▸**: trim, change case, remove accents, add a prefix, and more. **Extract ▸**: the first or last characters, text before or after a delimiter, a regular-expression match.
- **Date ▸**: year, quarter, month name, week, day of the week… **Start of ▸ / End of ▸** a month, quarter or year. **Age**, **Difference from another date…**, **Add or subtract time…**, **Format as text…**.
- **Yes/no** columns: **Invert**, **Keep yes / no / empty**.
- **JSON ▸**: expand keys into columns, extract a value by path, turn a list into rows.

The functions with options open a small dialog with a preview of the result.

## Change only some rows

**Replace Values…**, **Fill Missing Values…** and the function dialogs have an **Only rows where…** section. Tick it and add conditions: the change applies to the matching rows, and the others keep their value. If the result goes into a new column, that column is empty on the other rows. The step says which rows it touched, for example *Upper case product where region = north*.

**Set Value…** (Column → Clean) writes one value, or empty, into a column on the rows that match, like pandas `df.loc[condition, column] = value`:

![Set Value: product becomes Notebook in rows where product = Laptop](images/set-value.png)

> Set `status` to `old` in rows where `order_date` < 2024-01-01

The value must fit the column: a number column refuses `many`. The one-click functions (Upper case, Year…) change every row; to limit one, use its dialog or Set Value.

## Table menu: results in a new tab

| Operation | What it does |
|---|---|
| **Group By** (`Ctrl+G`) | One row per combination of the chosen columns, with calculations: number of rows, sum, mean, median, minimum, maximum, standard deviation, variance, first, last, most frequent, distinct count, or the list of values. |
| **Pivot Table** | One column per value of a category (for example one column per region), or a crosstab of counts. |
| **Unpivot (Columns to Rows)** | The opposite: several columns become name/value pairs. |
| **Transpose** | Rows become columns. |
| **Value Counts** | How often each value occurs. |
| **Describe All Columns** | Minimum, maximum, mean, standard deviation, quartiles and empty values of every column. |
| **Join with Another Tab…** | Match rows with another open tab on a key column (one on each side): inner, left, right or full outer join. |
| **Append Other Tabs…** | Add the rows of other open tabs below this one. Columns are matched by name, so their order doesn't matter, and a column only one tab has is empty in the other's rows. Choose **UNION** to drop duplicate rows. |

![The Group By dialog](images/group-by-dialog.png)

These make a different table, so the result opens in a **new tab**, named after what happened: `orders_by_region`, `orders_pivot`, `orders_join_customers`… The tab you ran it on keeps its data, steps and edits.

![A Group By result in its own tab, with the "from orders" chip and the unsaved dot](images/result-tab.png)

- **The result is a table of its own.** Edit its cells, add formula columns, run any operation on it.
- **Where it came from:** a chip by the table name, `from orders · Group By region`. Click it to go to the source tab; **↻** computes the result again from the source's current data (it asks first if you edited the result).
- **Not a file yet:** the tab shows the unsaved dot, `Ctrl+S` opens **Save As**, and closing it asks first. Once saved, it's an ordinary file tab.
- **Computed in the background,** with progress and **Stop** in the status bar.
- **Big results:** a result over 5,000,000 rows isn't kept in memory. ParVu offers to write it straight to a Parquet or CSV file and open that file.

Join and Append use the other tab's **current result**, including its steps, so you can filter a tab first and then join it.

A SQL query can make a new tab too: tick **Result in new tab** next to **Execute Query**.
