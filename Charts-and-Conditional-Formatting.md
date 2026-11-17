# Charts and Conditional Formatting

## Charts

Select a column (click a cell in it) and press `Ctrl+Shift+C`, click **Chart** above the table, or choose **Chart…** in the column menu. ParVu suggests a chart from the column's type: a date gives a line over time, a number its distribution, and text a bar per value.

![A bar chart of revenue by product, split by region](images/chart.png)

- **Type**: Bar, Line, Area, Scatter or Histogram. **Suggest a chart** picks one again.
- **Group by**: what goes along the axis.
- **Value**: what is measured (sum, mean, median, minimum, maximum, count, distinct count…) and of which column, or simply the number of rows.
- **Split by**: one series per value of a category, **stacked** or side by side. Past seven values, the rest is grouped as a gray "Other".
- **Group dates by**: day, week, month, quarter or year; *automatic* picks one from the date range.
- **Show**: the top N bars, the rest grouped as "Other", sorted by value or by label.
- **Title**: generated from your choices unless you type your own.

Hover over the chart for exact values, tick **Show the numbers as a table** to read them, and use **Save image…** to export a PNG or SVG. The colours are chosen to stay distinguishable for colour-blind readers, in light and dark themes.

**Charts work on huge files.** DuckDB does the counting and summing, and only the summary reaches the chart, so a chart of a hundred million rows takes seconds. It covers the tab's current result: filter or group first to chart a subset. While a chart is calculated, a progress bar with **Stop** shows above it, and changing a setting cancels the previous calculation.

## Conditional formatting

**View → Conditional Formatting** (or **Conditional Formatting…** in a column menu) colours cells:

- **Colour scale**: a stronger colour for larger numbers, from the column's minimum to its maximum.
- **Highlight cells that…** are equal to, not equal to, greater or less than, at least or at most, between, contain a text, or are empty, in the accent, secondary, warning or error colour.

Rules apply in order; later rules win. Formatting only changes how the table looks. It is not a step, and it isn't saved to the file.
