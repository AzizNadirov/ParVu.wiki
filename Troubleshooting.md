# Troubleshooting

## The window is blank, or ParVu doesn't start (Linux)

Start it from a terminal to see the error. On some graphics drivers this helps:

```bash
WEBKIT_DISABLE_DMABUF_RENDERER=1 parvu
```

With the snap, run `snap run parvu` from a terminal to see the error.

## The snap can't open a file, or forgets AI keys

The snap runs in a sandbox (see [Installation → Snap Store](Installation#snap-store)):

- Files outside your home folder, or in hidden folders: for disks under `/media` and `/mnt`, run `sudo snap connect parvu:removable-media`. For other places, copy the file into your home folder, or install ParVu from the [APT repository](Installation#apt-repository-recommended) instead.
- AI keys not kept between restarts: run `sudo snap connect parvu:password-manager-service`.

## "Windows protected your PC"

The installer isn't code-signed yet. Click **More info → Run anyway**.

## A column has the wrong type

- Dates read as text, or numbers like `1.234,56` read as text: right-click the header → **Read as**, and choose the right reading.
- Day and month swapped (a calendar icon with a question mark): **Read dates day first / month first** in the column menu, or set the default in **Settings → General → Column types**.
- A CSV file with semicolons, title lines or decimal commas: **File → Open with Options…**.

See [Column Types](Column-Types).

## Saving an Excel file removed its formatting

ParVu saves the **values** of every sheet; cell formatting, Excel formulas and charts are not kept. To keep the original as it was, use **Save As a Copy…** when ParVu asks, or **File → Save As** to a new file.

## I can't edit a cell

Cells are editable only while no transform is applied: the status bar says **Read-only** otherwise. Undo the steps or click **Reset Query**. Formula columns can't be typed into; edit their formula.

## An operation on a big file takes long

Look for the progress bar in the dialog or the status bar, and press **Stop** if you don't want to wait. See [Working with Large Files](Working-with-Large-Files) for what is slow and why.

## "Out of memory" errors

Lower **Settings → General → Query memory limit**, so DuckDB uses the disk sooner; also check the disk has free space. Filtering or choosing columns before a big sort, join or group by also helps.

## The AI client can't connect

- In ParVu, **AI → Connect an AI client** → **Allow AI clients to connect** must be ticked, and ParVu must be running.
- Run the command from that dialog once, then restart the client.
- See [AI Assistant and AI Clients](AI-Assistant-and-AI-Clients).

## Logs and crash reports

ParVu keeps a log in `~/.ParVu/logs/` (`%USERPROFILE%\.ParVu\logs` on Windows), one file per day. For more detail, start it with `PARVU_LOG=debug parvu`.

If ParVu crashes, it shows a crash report the next time it starts. From there you can copy the report, open the logs folder, or send it by email. Nothing is sent automatically. Logs can contain file paths and query text, so read them before sharing.

## Reporting a problem

[Open an issue](https://github.com/AzizNadirov/ParVu/issues) with:

- what you did and what happened;
- the ParVu version (**Help → About ParVu**) and your system;
- the file type and roughly how big it is;
- the relevant part of the log, or the crash report.
