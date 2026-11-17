# Column Types

Every column has a type, shown as an icon in its header:

| Icon | Type |
|---|---|
| `123` | whole numbers |
| `.00` | decimal numbers |
| `abc` | text |
| calendar | dates and timestamps |
| clock | times |
| switch | yes/no (boolean) |
| `{}` | JSON |
| *fx* | a [formula](Formulas) column |

## Detected when a file opens

Files often store dates and numbers as text, especially CSV files. When a file opens, ParVu reads the first 10,000 rows of each text column. If the values are dates, numbers, yes/no words or JSON, it gives the column that type. This happens for CSV, Parquet, JSON and Excel files. A column the file already stores with a real type (a Parquet date, for example) keeps it.

- Dates in many layouts are recognised: `2024-03-31`, `31.03.2024`, `03/31/2024`, `31 Mar 2024`, with or without times.
- Numbers like `1.234,56` (decimal comma) and `1 234,56` are read as numbers.
- `yes`/`no`, `true`/`false`, `Y`/`N` and similar become yes/no.
- A **calendar icon with a question mark** means the day/month order was a guess: in `03/04/2024`, either could come first. The default comes from your language, and you can change it in **Settings → General → Column types**.

## Read as: change how a column is read

Right-click a header → **Read as ▸** and choose another reading: text, a whole number, a number with a decimal comma, a date in a given order, and so on. For dates there's also **Read dates day first / month first**.

**Read as** changes the column at its source, so it is **not a transform**: cells stay editable, and every later step sees the new type. ParVu remembers the choice for that file and applies it next time, until the file changes.

To read every column as stored, switch off **Detect column types when a file opens** in Settings.

## Convert: with a preview, after other steps

**Change Type → Convert…** in the column menu converts the current result, as a step. It's the tool for messy columns:

- ParVu suggests a type from the values.
- You choose the details: a number written `1,234.5`, `1.234,5` or `1 234,5`; yes/no; a date in one of several formats; date and time; time; JSON; or Unix time in seconds, milliseconds or microseconds.
- A live preview shows values before and after and **marks the ones that don't convert**.
- It counts the failures on the first 100,000 rows; **Count all rows** checks the whole table (with a **Stop** button).
- **Show rows that don't convert** filters the table to those rows, so you can fix them.
- You choose what failures become: empty (NULL), or a value of your choice.

## When a CSV value doesn't fit

Type detection looks at the first rows. If a value deep in a CSV file doesn't fit (a letter in a column of numbers on row 3 million, say), ParVu notices the error, reads that column as text, and runs the query again. You see the result rather than an error.
