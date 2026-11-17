# Editing and Filling Cells

## Edit a cell

While the table shows the file as it is (no transform applied), you can edit it like a spreadsheet:

- Select a cell and start typing, or double-click it. **Enter** saves the value, **Esc** cancels.
- Edited cells are **highlighted** until you save.
- A value that doesn't fit the column's type (letters in a number column, say) is rejected with a message.
- Right-click → **Set to NULL** empties a cell.
- Each edit is a step: `Ctrl+Z` undoes it.

When a transform is applied (a filter, a group by, an SQL query…), the table is **read-only** and the status bar says so. Undo or **Reset Query** to edit again. Formula columns can't be typed into; [change their formula](Formulas) instead.

## Fill by dragging

Select one or more cells and drag the **small square at the bottom-right corner** of the selection, down, up, left or right. ParVu continues the series instead of copying:

| You select | You get |
|---|---|
| `1`, `2` | `3`, `4`, `5`… |
| `10`, `8` | `6`, `4`, `2`… |
| `1.50`, `1.75` | `2.00`, `2.25`… |
| `7` (one number) | `7`, `7`… (copied, as in Excel) |
| `2024-01-31` | `2024-02-01`, `2024-02-02`… (by day) |
| `2024-01-15`, `2024-02-15` | `2024-03-15`… (by month) |
| `2024-01-31`, `2024-02-29` | `2024-03-31`, `2024-04-30`… (month ends) |
| `Jan` / `January` / `Mon` | `Feb`, `Mar`… / `February`… / `Tue`… (also in Russian and Azerbaijani, keeping the case) |
| `Item 1` | `Item 2`, `Item 3`… |
| `INV-007` | `INV-008`, `INV-009`… (zeros kept) |
| anything else | the selection repeated |

Dragging up or left runs the series backwards. Each column (or row) of the selection continues its own series, and the whole fill is one step.

## Fill down, up, right, left

Select a block, then:

- `Ctrl+D` copies the **top** row of the selection down;
- `Ctrl+R` copies the **left** column to the right;
- **Edit → Fill → Fill Up / Fill Left** copy the bottom row up or the right column left.

These are also in the cell menu under **Fill**.

## Fill a series with a step

**Edit → Fill → Series…** fills the selection from its first cell with a step you choose:

![The Fill Series dialog](images/series-dialog.png)

- **Fill** down each column or right along each row.
- **Linear** adds the step (`1, 3, 5…`); **Growth** multiplies by it (`2, 6, 18…`); **Date** steps by days, weeks, months or years.
- **Stop at** ends the series early, for example at `100` or `2025-12-31`.
- The preview shows the first values before you apply.

## Save your edits

`Ctrl+S` writes the edits into the file. See [Saving and Exporting](Saving-and-Exporting).
