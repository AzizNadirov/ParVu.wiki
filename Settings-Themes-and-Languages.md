# Settings, Themes and Languages

## Settings

**File → Settings…**

![The Settings dialog](images/settings.png)

**General**
- **Rows Per Page**: how many rows a page shows (500 by default).
- **Max Rows (LIMIT)**: the largest `LIMIT` the query editor suggests.
- **Save File History**: keep the list of recent files.
- **Warn when closing with applied transforms**.
- **Copy tuple sample size**: the default for **Copy Values as Tuple**.
- **Column types**: **Detect column types when a file opens** (see [Column Types](Column-Types)), and the order of day and month in dates like `03/04/2024`: automatic (from your language), day first, or month first.
- **Query memory limit** (see [Working with Large Files](Working-with-Large-Files#memory)).
- **Language**.

**Theme**: the active theme and fonts for the SQL editor and the table.

**Advanced**: the default query, crash reporting, and the bug-report email.

**Warnings**: the large-dataset warning and its limits.

**Reset to Defaults** restores everything. Settings are stored in `~/.ParVu/settings/settings.json`.

## Themes

**View → Theme…** lists the themes with a live preview:

- **Excel Material** (default), **Material Light** and **Material Dark**;
- **ParVu Light**, **ParVu Black** and **Jupyter**;
- your own themes: **Import…** a theme file, or **Export…** one to start from. [THEMES.md](https://github.com/AzizNadirov/ParVu/blob/main/docs/THEMES.md) describes the format.

![ParVu with the Material Dark theme](images/dark-theme.png)

## Languages

**View → Language…**: English, Russian (Русский) or Azerbaijani (Azərbaycan dili). The interface switches at once, without a restart. The language also sets the default order of day and month when ParVu reads dates.

## The window

**View → Query Editor**, **View → Collapse SQL Query Panel** and **View → Applied Steps** hide, collapse or show those panels, to give the table more room. ParVu remembers them, along with the query panel's height and the AI assistant panel; they're also in **Settings → General → View**. New installs start with the query panel and Applied Steps collapsed.
