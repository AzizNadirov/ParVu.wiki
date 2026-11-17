# Transforming Data

You don't need SQL to reshape a table. Every operation below opens a dialog, shows what it will do, and becomes a [step](Querying-with-SQL-and-Expressions#applied-steps-undo-and-reset) you can undo with `Ctrl+Z`. The file on disk changes only when you save.

The most common ones also have buttons above the table: **Filter**, **Group by**, **Chart**, **Math Operation**, **Join** and **Append**. Right-clicking a column header offers the operations that fit that column, with the column already chosen.

## Filter rows

**Data → Filter Rows** (`Ctrl+Shift+L`). Add conditions and choose whether rows must match **all** of them (AND) or **any** (OR).

![The Filter Rows dialog](images/filter-dialog.png)

Conditions: equal, not equal, less or greater than, between, contains, starts or ends with, matches a regular expression, one of a list, is empty (NULL) or blank. Text comparisons ignore case unless you tick **Aa**; dates are written `2024-12-31`.

Quicker ways to filter:
- right-click a cell → **Filter by this value**;
- right-click a header → **Show Unique Values…**, tick values, **Apply Filter**;
- for dates, the column menu's **Filter dates ▸** (last 7 days, this month, year to date…).

## Group, pivot and summarise (Reshape menu)

| Operation | What it does |
|---|---|
| **Group By** (`Ctrl+G`) | One row per combination of the chosen columns, with calculations: number of rows, sum, mean, median, minimum, maximum, standard deviation, variance, first, last, most frequent, distinct count, or the list of values. |
| **Pivot Table** | One column per value of a category (for example one column per region), or a crosstab of counts. |
| **Unpivot (Columns to Rows)** | The opposite: several columns become name/value pairs. |
| **Transpose** | Rows become columns. |
| **Value Counts** | How often each value occurs. |
| **Describe All Columns** | Minimum, maximum, mean, standard deviation, quartiles and empty values of every column. |

![The Group By dialog](images/group-by-dialog.png)

## Clean and reorganise (Data menu)

| Operation | What it does |
|---|---|
| **Sort** | Sort by several columns, each ascending or descending. A header click sorts by one column. |
| **Choose and Reorder Columns** | Keep some columns and put them in order. |
| **First, Last or Random Rows** | Keep the first or last N rows, or a random sample. |
| **Fill Missing Values** | Replace empty values with a fixed value, the previous or next value, or the column's mean, median or most frequent value. |
| **Drop Null Values…** | Remove rows where a column is empty, or holds a placeholder such as `-1` or `N/A`. |
| **Drop Duplicates** | Keep the first or last of rows that repeat, across all columns or chosen ones. |
| **Replace Values…** | Replace text, optionally ignoring case or with a regular expression. |
| **Split Column** | Split one column into several at a separator, like Excel's Text to Columns. |
| **Merge Columns…** | Join several columns into one, with a separator. |
| **Bin Values** | Put numbers into ranges: equal width, equal count, or your own limits. |

## Combine and calculate (Operations menu)

| Operation | What it does |
|---|---|
| **Join** | Match rows with another open tab on a key column (one on each side): inner, left, right or full outer join. |
| **Append** | Add the rows of other open tabs below this one (SQL `UNION ALL`; columns are matched by position, so the tables need the same columns in the same order). Choose **UNION** instead to drop duplicate rows. |
| **Math Operation** | Add a column computed by an [expression](Querying-with-SQL-and-Expressions#expressions). |
| **Running Totals, Ranks and Rolling** | Cumulative sum, minimum, maximum, mean or count; previous or next value, difference and percent change; rank (five ways to break ties); rolling mean, sum, minimum, maximum or standard deviation over N rows. Overall, or within groups. |

Join and Append use the other tab's **current result**, including its steps. So you can filter a tab first and then join it.

## Column functions

Right-click a header to find functions for that column's type:

- **Text ▸**: trim, change case, remove accents, add a prefix, and more. **Extract ▸**: the first or last characters, text before or after a delimiter, a regular-expression match.
- **Date ▸**: year, quarter, month name, week, day of the week… **Start of ▸ / End of ▸** a month, quarter or year. **Age**, **Difference from another date…**, **Add or subtract time…**, **Format as text…**.
- **Yes/no** columns: **Invert**, **Keep yes / no / empty**.
- **JSON ▸**: expand keys into columns, extract a value by path, turn a list into rows.

Each opens a small dialog with a preview of the result, and adds a step.
