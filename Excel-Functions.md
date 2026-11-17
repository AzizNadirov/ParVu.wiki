# Excel Functions

About 100 of Excel's most used functions work in [formulas](Formulas) and in [expression mode](Querying-with-SQL-and-Expressions#expressions) under their Excel names and argument order. The same list is in the app: **Help → Expression Language Guide → Excel functions**.

How Excel's ideas map to ParVu:

| In Excel | In ParVu |
|---|---|
| a column, `B:B` | `[price]`: inside `SUM`, `AVERAGE`, `COUNTIF`… it's the column's total |
| a range across a row, `B2:D2` | `[q1:q4]`: the columns from `q1` to `q4` of the same row |
| another sheet's range, `Prices!A:B` | another open tab: `prices[id:price]`, `prices[id]` |
| `=` to compare | `=` or `==`: `IF([region] = "North", 1, 0)` |
| criteria `">10"`, `"<>"`, `"North*"` | the same strings: `COUNTIF([region], "North")`, `SUMIF([qty], ">10")` |
| `COUNTIF(A:A, A2)` (rows like this one) | `COUNTIF([region], [region])` |

Functions that don't fit a formula (they return a whole table, or work by position) point to the menu that does the job.

## Math

| Excel | In ParVu | Example |
|---|---|---|
| `SUM` | same name: Sum of all values. | `SUM(sales[revenue])` |
| `SUMPRODUCT` | same name: Multiplies the columns row by row and adds it all up: the column total of the products. | `SUMPRODUCT([qty], [price])` |
| `PRODUCT` | same name: Multiplies its arguments (a range like [a:c] counts as its columns). | `PRODUCT([qty], [price])` |
| `ROUND` | same name: Round to given decimal places. | `ROUND(sales[revenue], 2)` |
| `ROUNDUP` | same name: Rounds away from zero to `digits` decimals. | `ROUNDUP([price] * 1.18, 2)` |
| `ROUNDDOWN` | same name: Rounds towards zero to `digits` decimals. | `ROUNDDOWN([price], 1)` |
| `MROUND` | same name: Rounds to the nearest multiple. | `MROUND([minutes], 15)` |
| `INT` | same name: Rounds down to the whole number below. | `INT([price])` |
| `TRUNC` | same name: Cuts off the decimals after `digits` (towards zero). | `TRUNC([price])` |
| `CEILING` | same name: Rounds up to a multiple of `significance`. | `CEILING([price], 0.05)` |
| `FLOOR` | `FLOOR.MATH`: Rounds down to a multiple of `significance` (Excel's FLOOR(number, significance) means the same). | `FLOOR.MATH([price], 0.5)` |
| `ABS` | same name: Absolute value. | `ABS(sales[discount])` |
| `SIGN` | same name: -1, 0 or 1 by the sign of the value. | `SIGN(sales[change])` |
| `MOD` | same name: Remainder of a division. | `MOD(sales[id], 10)` |
| `POWER` | same name: Raise base to exponent power. | `POWER(2, 10)` |
| `SQRT` | same name: Square root. | `SQRT(sales[revenue])` |
| `EXP` | same name: e raised to the value. | `EXP(sales[rate])` |
| `LN` | same name: Natural logarithm. | `LN(sales[price])` |
| `LOG` | same name: Logarithm in `base` (10 by default). | `LOG([value], 2)` |
| `LOG10` | same name: Base-10 logarithm. | `LOG10(sales[price])` |
| `PI` | same name: The number π. | `PI() * POWER([radius], 2)` |
| `QUOTIENT` | same name: The whole-number part of a division. | `QUOTIENT([minutes], 60)` |
| `RAND` | same name: A random number from 0 to 1 (new each time the table is read). | `RAND()` |
| `RANDBETWEEN` | same name: A random whole number from `bottom` to `top` (new each time the table is read). | `RANDBETWEEN(1, 6)` |

## Statistics

| Excel | In ParVu | Example |
|---|---|---|
| `AVERAGE` | same name: The column's average (same as AVG). | `[price] / AVERAGE([price])` |
| `COUNT` | same name: Count of rows. | `COUNT(sales[id])` |
| `COUNTA` | same name: How many values the column has (empty ones left out). | `COUNTA([email])` |
| `COUNTBLANK` | same name: How many values of the column are empty. | `COUNTBLANK([email])` |
| `MIN` | same name: Minimum value. | `MIN(sales[revenue])` |
| `MAX` | same name: Maximum value. | `MAX(sales[revenue])` |
| `MEDIAN` | same name: The column's median (middle value). | `MEDIAN([price])` |
| `MODE` | same name: The column's most frequent value. | `MODE([price])` |
| `STDEV` | same name: The column's standard deviation (sample). | `STDEV([price])` |
| `STDEV.P` | same name: The column's standard deviation (whole population). | `STDEV.P([price])` |
| `VAR` | same name: The column's variance (sample). | `VAR([price])` |
| `VAR.P` | same name: The column's variance (whole population). | `VAR.P([price])` |
| `LARGE` | same name: The k-th largest value of the column. | `LARGE([score], 3)` |
| `SMALL` | same name: The k-th smallest value of the column. | `SMALL([score], 1)` |
| `PERCENTILE` | same name: The column's k-th percentile, k from 0 to 1. | `PERCENTILE([price], 0.9)` |
| `QUARTILE` | same name: The column's quartile: 0 minimum, 1, 2 (median), 3, 4 maximum. | `QUARTILE([price], 1)` |
| `CORREL` | same name: The correlation of two columns (-1 to 1). | `CORREL([ads], [sales])` |
| `RANK` | use Column → Transform → Running Totals, Ranks and Rolling → Rank | |

## Conditional totals

| Excel | In ParVu | Example |
|---|---|---|
| `COUNTIF` | same name: How many rows meet the criteria: a value ('North', 5) or a comparison ('>10', '<>0', '>=2024-01-01'); * and ? are wildcards. With a column of this row, e.g. COUNTIF([region], [region]), it counts the rows like this one. | `COUNTIF([region], 'North')` |
| `COUNTIFS` | same name: How many rows meet every criteria (pairs of range and criteria). | `COUNTIFS([region], 'North', [qty], '>5')` |
| `SUMIF` | same name: The total of `sum_range` (or `range`) over the rows that meet the criteria. | `SUMIF([region], 'North', [amount])` |
| `SUMIFS` | same name: The total of `sum_range` over the rows that meet every criteria. | `SUMIFS([amount], [region], 'North', [qty], '>5')` |
| `AVERAGEIF` | same name: The average of `average_range` (or `range`) over the rows that meet the criteria. | `AVERAGEIF([qty], '>0')` |
| `AVERAGEIFS` | same name: The average of `average_range` over the rows that meet every criteria. | `AVERAGEIFS([amount], [region], 'North')` |
| `MAXIFS` | same name: The largest `max_range` value among the rows that meet every criteria. | `MAXIFS([amount], [region], [region])` |
| `MINIFS` | same name: The smallest `min_range` value among the rows that meet every criteria. | `MINIFS([amount], [region], 'North')` |

## Logical

| Excel | In ParVu | Example |
|---|---|---|
| `IF` | same name: Return true_value if condition is true, else false_value. | `IF(sales[revenue] > 100, 'high', 'low')` |
| `IFS` | same name: The value of the first condition that is TRUE; empty when none is. Pairs of condition, value. | `IFS([score] >= 90, 'A', [score] >= 80, 'B', TRUE, 'C')` |
| `IFERROR` | same name: `value`, or `value_if_error` when it fails (bad conversion, division by zero) or is empty. | `IFERROR([total] / [qty], 0)` |
| `IFNA` | same name: `value`, or `value_if_na` when it is empty. | `IFNA(XLOOKUP([id], prices[id], prices[price]), 0)` |
| `AND` | same name: TRUE when every argument is TRUE. | `AND([qty] > 0, [price] > 0)` |
| `OR` | same name: TRUE when any argument is TRUE. | `OR([region] = 'North', [region] = 'East')` |
| `NOT` | same name: Reverses TRUE and FALSE. | `NOT([returned])` |
| `XOR` | same name: TRUE when an odd number of arguments is TRUE. | `XOR([paid], [refunded])` |
| `SWITCH` | same name: Compares `expression` with each value and returns the matching result; an odd last argument is the default. | `SWITCH([code], 'N', 'North', 'S', 'South', 'Other')` |
| `CHOOSE` | same name: The value at position `index` (1, 2, …). | `CHOOSE(WEEKDAY([date], 2), 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun')` |
| `TRUE` | use Write TRUE | |
| `FALSE` | use Write FALSE | |

## Information

| Excel | In ParVu | Example |
|---|---|---|
| `ISBLANK` | same name: TRUE when the value is empty (NULL or empty text). | `ISBLANK([email])` |
| `ISNUMBER` | same name: TRUE when the value is a number (not text that looks like one). | `ISNUMBER([amount])` |
| `ISTEXT` | same name: TRUE when the value is text. | `ISTEXT([code])` |
| `ISEVEN` | same name: TRUE for even numbers. | `ISEVEN([row_id])` |
| `ISODD` | same name: TRUE for odd numbers. | `ISODD([row_id])` |
| `NA` | same name: An empty value (Excel's #N/A). | `IF([qty] > 0, [qty], NA())` |

## Text

| Excel | In ParVu | Example |
|---|---|---|
| `LEFT` | same name: The first count characters. | `LEFT(sales[code], 2)` |
| `RIGHT` | same name: The last count characters. | `RIGHT(sales[code], 4)` |
| `MID` | same name: `length` characters starting at position `start` (1 is the first). | `MID([code], 3, 2)` |
| `LEN` | same name: Length of text. | `LEN(products[name])` |
| `FIND` | same name: Position of `find_text` in `within_text` (case-sensitive); empty when not found. | `FIND('-', [code])` |
| `SEARCH` | same name: Position of `find_text` in `within_text`, ignoring case; empty when not found. | `SEARCH('ltd', [company])` |
| `SUBSTITUTE` | same name: Replaces every `old_text` with `new_text`. | `SUBSTITUTE([phone], ' ', '')` |
| `REPLACE` | use LEFT, MID and RIGHT for positions; ParVu's REPLACE(text, old, new) replaces text | |
| `UPPER` | same name: Convert text to uppercase. | `UPPER(products[name])` |
| `LOWER` | same name: Convert text to lowercase. | `LOWER(products[name])` |
| `PROPER` | same name: Capitalises the first letter of each word. | `PROPER([name])` |
| `TRIM` | same name: Remove leading and trailing whitespace. | `TRIM(products[name])` |
| `CLEAN` | same name: Removes non-printable characters (line breaks, tabs…). | `CLEAN([comment])` |
| `CONCAT` | same name: Concatenate strings. | `CONCAT(products[name], ' - ', products[category])` |
| `CONCATENATE` | same name: Joins texts (empty values count as empty text). | `CONCATENATE([first], ' ', [last])` |
| `TEXTJOIN` | same name: Joins texts with `delimiter`, skipping empty ones when `ignore_empty` is TRUE. A range [a:c] counts as its columns. | `TEXTJOIN(', ', TRUE, [street], [city], [zip])` |
| `TEXT` | same name: The value as text in an Excel format: '0.00', '#,##0', '0%', 'dd.mm.yyyy', 'mmm yyyy', 'dddd', 'hh:mm'… | `TEXT([date], 'dd.mm.yyyy')` |
| `VALUE` | same name: The number in a text (thousands commas allowed); empty when it isn't one. | `VALUE([amount_text])` |
| `REPT` | same name: Repeats `text`. | `REPT('*', [stars])` |
| `EXACT` | same name: TRUE when both texts are exactly equal, case included. | `EXACT([code], [code_check])` |
| `TEXTBEFORE` | same name: The text before the first `delimiter`; empty when there is none. | `TEXTBEFORE([email], '@')` |
| `TEXTAFTER` | same name: The text after the first `delimiter`; empty when there is none. | `TEXTAFTER([email], '@')` |

## Date and time

| Excel | In ParVu | Example |
|---|---|---|
| `TODAY` | same name: Current date. | `TODAY()` |
| `NOW` | same name: Current timestamp. | `NOW()` |
| `DATE` | same name: The date from a year, month and day; months and days past the end roll over (month 13 is January). | `DATE([year], [month], 1)` |
| `TIME` | same name: The time of day. | `TIME(9, 30, 0)` |
| `YEAR` | same name: Extract year from date. | `YEAR(orders[date])` |
| `MONTH` | same name: Extract month from date. | `MONTH(orders[date])` |
| `DAY` | same name: Extract day from date. | `DAY(orders[date])` |
| `HOUR` | same name: Hour (0-23). | `HOUR(events[time])` |
| `MINUTE` | same name: Minute (0-59). | `MINUTE(events[time])` |
| `SECOND` | same name: The seconds (0–59). | `SECOND([created])` |
| `WEEKDAY` | same name: The day of the week: 1 (Sunday) to 7 by default; type 2: 1 (Monday) to 7; type 3: 0 (Monday) to 6. | `WEEKDAY([date], 2)` |
| `WEEKNUM` | same name: The week of the year; the week with 1 January is week 1. Weeks start on Sunday (type 1) or Monday (type 2). | `WEEKNUM([date])` |
| `ISOWEEKNUM` | same name: The ISO week of the year (weeks start on Monday). | `ISOWEEKNUM([date])` |
| `EDATE` | same name: The date `months` months later (earlier when negative); 31 January + 1 is 28 or 29 February. | `EDATE([start], 3)` |
| `EOMONTH` | same name: The last day of the month, `months` months later. | `EOMONTH([date], 0)` |
| `DATEDIF` | same name: Complete years ("Y"), months ("M") or days ("D") between two dates; "MD" and "YM" give the days or months left over. | `DATEDIF([birth], TODAY(), 'Y')` |
| `DAYS` | same name: Days from `start_date` to `end_date`. | `DAYS([due], TODAY())` |
| `NETWORKDAYS` | same name: Working days (Monday to Friday) from `start_date` to `end_date`, both included. | `NETWORKDAYS([start], [end])` |
| `YEARFRAC` | same name: The fraction of a year between two dates (30/360, Excel's default basis). | `YEARFRAC([start], [end])` |
| `DATEVALUE` | same name: The date in a text like 2024-03-31; empty when it isn't one. | `DATEVALUE([date_text])` |

## Lookup

| Excel | In ParVu | Example |
|---|---|---|
| `XLOOKUP` | same name: Finds `lookup_value` in a column of another table and returns the same row's value from another column; `if_not_found` (or empty) when there is no match. | `XLOOKUP([id], prices[id], prices[price], 0)` |
| `VLOOKUP` | same name: Finds `lookup_value` in the first column of a range of another table (prices[id:price]) and returns column `column_number` of that row. Exact matches only. | `VLOOKUP([id], prices[id:price], 2, FALSE)` |
| `INDEX` | use XLOOKUP to find a value; Rows → First, Last or Random Rows for rows by position | |
| `MATCH` | use XLOOKUP to find a value; FIND or SEARCH for a position in text | |
| `HLOOKUP` | use Table → Transpose, then XLOOKUP | |
| `LOOKUP` | use XLOOKUP | |
| `OFFSET` | use PREV and NEXT for neighbouring rows | |

## Tables and arrays

| Excel | In ParVu | Example |
|---|---|---|
| `FILTER` | use Rows → Filter Rows | |
| `SORT` | use Rows → Sort | |
| `UNIQUE` | use Column → Analyze → Unique Values, or Rows → Drop Duplicates | |
| `TRANSPOSE` | use Table → Transpose | |
| `SUBTOTAL` | use Table → Group By | |
| `GROUPBY` | use Table → Group By | |
| `PIVOTBY` | use Table → Pivot Table | |

