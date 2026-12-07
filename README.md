# RadioDJ Butler

**A database maintenance and event-editing utility for RadioDJ users.**
Version 1.23 · Windows 10/11 (64-bit) · Freeware

RadioDJ Butler takes care of the routine chores that keep a RadioDJ database healthy: checking, analyzing and optimizing tables, making verified backups, restoring them safely, browsing library statistics, and viewing and editing RadioDJ **Events** without opening the RadioDJ event editor. It can also run unattended from a RadioDJ event, Windows Task Scheduler, or our own JackRabbit Task Scheduler.

It started life as a couple of batch files launched from a RadioDJ event, and grew into a proper program because batch language is not exactly easy to work with. RadioDJ Forever!

<img width="1002" height="755" alt="RadioDJ_Butler_MWn3mnknb2" src="https://github.com/user-attachments/assets/dcdd9554-fa4b-4994-80d9-da15aec58c48" />

---

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation and first run](#installation-and-first-run)
- [Quick start](#quick-start)
- [The Main tab: database tasks](#the-main-tab-database-tasks)
- [The Events tab](#the-events-tab)
- [The Statistics tab](#the-statistics-tab)
- [The Restore tab](#the-restore-tab)
- [The DB Config tab](#the-db-config-tab)
- [Command line and scheduling](#command-line-and-scheduling)
- [Files the program creates](#files-the-program-creates)
- [Safety notes](#safety-notes)
- [Troubleshooting](#troubleshooting)
- [Support and contact](#support-and-contact)
- [License](#license)

---

## Features

- **Connection test** that checks the server, the login *and* that the database name exists.
- **Check, Analyze and Optimize** with every table's own result verified. A damaged table is reported as a failure, not a success.
- **Verified backups** (`mysqldump`) into a `Backups` folder next to the program. A backup only counts as good if the file is large enough and ends with mysqldump's "Dump completed" line; failed or partial files are deleted.
- **Guarded Restore tab** with an optional safety backup first, an optional clean restore, double confirmation, and a table count afterwards.
- **Statistics:** library totals plus an overview of tracks by type and eleven detailed lists (most/least played, never played, not played for the longest time, recently added, longest, shortest, disabled, top artists, and more). Read-only: it never changes the database.
- **Events editor:** browse, edit and save RadioDJ Events (type, time, date, days, hours, category, actions) in a layout that follows RadioDJ's own editor. Event ID numbers are shown for use with `JRR_RadioDJ_REST_helper`.
- **JRRun path trimmer** that shortens `Run Application` paths in event actions after showing you exactly what will change.
- **Unattended mode** through command line switches (`-backup`, `-optimize`) with exit codes, for RadioDJ events or Task Scheduler.
- **Four color themes** (Classic Blue, High Contrast, Warm Sand, Forest Green), a resizable window, and remembered window size and column widths.
- **Logging** of everything to a text log file.

---

## Requirements

| Item | Notes |
|---|---|
| Windows 10 or 11, 64-bit | |
| RadioDJ's MySQL / MariaDB database | The program talks to the database server directly. |
| `mysql.exe` and `mysqldump.exe` | `mysql.exe` and `mysqldump.exe` are searched for the first time they are needed, in this order: the program folder, `C:\JRR_Bin\`, a `JRR_Bin` folder beside the program, the system PATH, then the Program Files folders.   |

In the unlikely event that the .exe files cannot be automatically located, copy
them from your  MySQL/MariaDB installation (the "bin" folder) into the program
folder.

---

## Installation and first run

1. Put `RadioDJ_Butler.exe` in a folder of its own that **is writable** (not under *Program Files*). Backups, the settings file and the log are created next to it.
2. Make sure `mysql.exe` and `mysqldump.exe` can be found (see above).
3. Start the program. Only one copy of the normal window can run at a time; starting a second copy brings the first to the front.
4. Go to the **DB Config** tab and enter your connection details (next section).

The window is resizable. Its minimum size is 1000 × 720 so that the Events editor fits.

---

## Quick start

1. **DB Config tab:** enter *Host*, *Port*, *Database name*, *Username* and *Password*, then press **Save Config**.
2. **Main tab:** press **Test Connect**. The status line on the DB Config tab shows the result: green = connected, red = failed, gold = not tested yet.
3. Press **Check**, **Analyze**, **Backup** or **Optimize**. Each task tests the connection first. Progress and results appear in the log pane. The program stays responsive and the task buttons are disabled while a task runs.

The default port is 3306. The settings file is created for you the first time you save.

---

## The Main tab: database tasks

| Button | What it does |
|---|---|
| **Test Connect** | Checks the server, the username/password **and** that the database name exists. |
| **Check** | Runs `CHECK TABLE` on the songs table. A table the server reports as damaged counts as a failure. |
| **Analyze** | Runs `ANALYZE TABLE` on the songs table (refreshes the statistics used to plan queries). |
| **Backup** | `mysqldump` of the whole database into the `Backups` folder next to the program, named `RadioDJ_<database>_Backup_<date>_<time>.sql`. See below for what makes a backup "successful". |
| **Optimize** | Runs `OPTIMIZE TABLE` on every table of the database (views are skipped). Each table's own result is checked. If no tables are found, the database name is probably wrong and the task is reported as failed. |

A backup is only reported as successful when the file is large enough **and** ends with mysqldump's *Dump completed* line. A failed or partial file is deleted so you never mistake it for a good one.

A single mysql command is stopped after 5 minutes, and a backup after 2 hours.

---

## The Events tab

RadioDJ **Events** are its scheduled and triggered actions. The Events tab lists every event with its ID number and lets you edit them. The editor on the right follows the layout of RadioDJ's own event editor.

<img width="1186" height="899" alt="RadioDJ_Butler_Q1S78yxtqQ" src="https://github.com/user-attachments/assets/f7734cf7-e45b-40af-97e2-703b6993e6be" />

Butler edits the same database that RadioDJ uses, so an event changed here is changed for RadioDJ too. Make a backup first if you are unsure.

### Working with events

- **Refresh** reads the event list and the category names from the database again.
- **Click an event** in the list to load it into the editor. The data is always read fresh from the database.
- **Save Event** writes the editor to the database.
- **Reload** throws away your edits and reads the event from the database again.
- If the event on screen has been **modified**, Butler asks before it is replaced by another one: *Discard the current event edits and load the selected event?*

### The editor

| Frame | Fields |
|---|---|
| **Details** | *Event ID* (read only), *Event Name*, *Event Type*, *Event Category* (the names come from the database's `events_categories` table), and the *Enabled* box. |
| **Hour** | *Event Hour* (hour:minute), *Smart Timing*, *Grouped Event*. Seconds already stored with the event are preserved when you save. |
| **Only on Date** | The date used by the date-based event types. |
| **Days** | MON TUE WED THU FRI SAT SUN, with **Select ALL** and **Clear ALL** buttons at the right of the frame. |
| **Hours** | 24 boxes, labelled 1 to 23 and then 0 (the first hour of the day), with their own **Select ALL** and **Clear ALL** buttons. |
| **Event Actions / DATA** | One action per line, exactly as RadioDJ stores them, for example `Run Application|JRRun|RadioDJ_Linked_Bumper_Updater.exe`. |

If an event refers to a category that no longer exists, the category box shows *(unknown category N)* so the value is not lost.

### Event types and which controls they use

Controls that RadioDJ ignores for the chosen type are greyed out.

| Event Type | Used | Greyed out |
|---|---|---|
| One Time Only | Time, Smart Timing, Date | Days, Hours |
| Repeat by Day | Days, Time, Smart Timing | Date, Hours |
| Repeat by Day and Hour | Days, Hours, Smart Timing | Date |
| Manual Event | Name, Category, Enabled, Actions | Time, Smart Timing, Date, Days, Hours |
| Start-up Event | Name, Category, Enabled, Actions | Time, Smart Timing, Date, Days, Hours |
| Repeat by Date | Date, Time, Smart Timing | Days, Hours |
| Repeat by Date and Hour | Date, Hours, Smart Timing | Days |

For the two **"and Hour"** types, the hour part of the time is ignored and only the **minutes** are used. A hint under the Hour frame says so. *Grouped Event* is greyed out for all event types.

The Select ALL / Clear ALL buttons are greyed out whenever the boxes they control are. Clear ALL leaves nothing ticked, so tick at least one box again before saving an event type that uses days or hours.

### How days and hours are stored

Butler stores days and hours exactly the way RadioDJ does, as ampersand-separated values:

- **Days:** MON–SAT = `&1` to `&6`, and **SUN = `&0`**.
- **Hours:** `&1` to `&23`, and **the first hour of the day = `&0`** (the box labelled *0*, shown last).
- **Everything ticked** is saved as a single `&`.

Example: MON, TUE, WED, THU, SAT, SUN is stored as `&1&2&3&4&6&0`. Hours 1, 2, 3, 23 and 0 are stored as `&1&2&3&23&0`.

> Earlier Butler versions wrote Sunday as `&7` and hour 0 as `&24`. Those values are still read correctly, and are corrected the next time the event is saved.

### Trim JRRun Events

Some events launch programs through the **JRRun** helper, with the path written out in full, for example `Run Application|R:\JRR_Bin\JRRun|SomeProgram.exe`. **Trim JRRun Events** scans the events in the database and shortens any `Run Application` path that ends in `JRRun` or `JRRun.exe` down to plain `JRRun`.

1. Press **Trim JRRun Events**.
2. Butler shows a preview of every change it would make.
3. Confirm, and the changes are written to the database. The step cannot be undone automatically.

The scan works on the **database**, not on what is on screen, so it does not see unsaved edits. If the event on screen has been modified, Butler asks first:

- **Yes:** save the event, then continue.
- **No:** discard the changes, then continue.
- **Cancel:** stop; nothing is changed.

---

## The Statistics tab

**Read-only: it never changes the database.** The first time you open the tab the data is read automatically; **Refresh** reads it again. The lines under the *View* box summarize the whole library: tracks, enabled/disabled, never played, total length, plays, artists and dates.

<img width="1186" height="899" alt="RadioDJ_Butler_70plFhDE4P" src="https://github.com/user-attachments/assets/9c6289cd-d7e9-4782-bb92-a2cc59bd29bb" />

<img width="1186" height="899" alt="RadioDJ_Butler_Jv32VgabQV" src="https://github.com/user-attachments/assets/a58a2d12-c789-4130-aaba-c1fbdbe34139" />

<img width="1186" height="899" alt="RadioDJ_Butler_uZmHoKEW0m" src="https://github.com/user-attachments/assets/3b55ff12-3944-4e20-9121-3bee0485f15e" />

| Control | Purpose |
|---|---|
| **View** | *Overview* shows a table of every track type. The other entries are detailed lists: most played, least played (at least once), never played, not played for the longest time, most recently played, recently added, longest, shortest, disabled, most played artists, and artists with the most tracks. |
| **Track type** | Limits a list to one type (Music, Jingle, ...). The box offers the types found in your database. |
| **Show** | How many rows to list: 25, 50, 100, 250, 500 or 1000. |

Notes:

- The lists use the same custom-drawn grid as *RadioDJ Track History List Maker*: zebra rows, numbers right-aligned.
- On the DB Config tab, **List rows** lets each track use 1, 2 or 3 text lines. Long text wraps instead of being cut off.
- **Plays** is RadioDJ's own play counter (`count_played`). Tracks added or reset recently have low numbers.
- *Disabled tracks* and *Recently added tracks* need the `enabled` and `date_added` columns. If your RadioDJ version does not have them, that item says so.

---

## The Restore tab

Puts a backup file (`.sql`) back into the database named on the DB Config tab.

<img width="1186" height="899" alt="RadioDJ_Butler_vLXnMscYQN" src="https://github.com/user-attachments/assets/f90c3c00-d4cc-4df0-a90f-0a2ed6c4850f" />

> **Close RadioDJ first!** Everything changed since the backup was made is lost. That is what a restore does.

1. Press **Browse** and choose the backup file. The dialog opens in the `Backups` folder. The file's size, date and a completeness check are shown under the file name.
2. **Safety backup** (ticked by default): the current database is backed up first. If that backup fails, the restore is cancelled and nothing has been changed. Untick it only if the database is too damaged to back up.
3. **Clean restore** (unticked by default): erases the whole database first so nothing old is left over. Without it, tables in the backup replace tables with the same names and other tables are left alone.
4. Press **Restore Backup** and confirm (a clean restore asks twice). Progress appears on the Main tab. A large database can take several minutes.

The database is created automatically if it does not exist. When the restore finishes, the tables are counted to make sure something came back.

A restore **cannot** be started from the command line.

---

## The DB Config tab

<img width="1186" height="899" alt="RadioDJ_Butler_9Lk1C6pX8o" src="https://github.com/user-attachments/assets/84ad5483-05d5-4501-b674-a21ef8e374dd" />

| Setting | Notes |
|---|---|
| Host, Port, Database, Username, Password | Your RadioDJ database connection. An empty password is allowed. |
| **Save Config / Load Config** | Write / read the settings file. Settings are also saved automatically when the program closes. |
| **Status line** | Green = connected, red = failed, gold = not tested yet. It resets when you Save or Load. |
| **List rows** | How many text lines each track may use in the Statistics lists (1, 2 or 3). |
| **Color theme** | Classic Blue, High Contrast, Warm Sand or Forest Green. The choice is remembered. |

**Ctrl+T** (or *View → Next Color Theme*) switches to the next theme.

The column widths of the Events and Statistics lists are remembered between launches. The *Event Name*, *Track Type* and *Title* columns always fill whatever width the other columns leave over, so they follow the window size.

> The password is stored as **plain text** in the settings file. It is never written to the log file. Keep the program folder somewhere only trusted users can read.

---

## Command line and scheduling

Butler can run a task without any window, from a RadioDJ event (*Run Application*), Windows Task Scheduler, or our own JackRabbit Task Scheduler:

```
RadioDJ_Butler.exe -backup
RadioDJ_Butler.exe -optimize
```

The switches may also be written with two dashes or a slash (for example `--backup` or `/backup`).

- The program runs **minimized** using the **saved settings**, never shows a dialog, and does not change the settings file.
- It can run while the normal window is open.
- Everything is recorded in the log file.

**Exit codes**

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Failure |
| 3 | Another command line run was already in progress |

Set up and test your connection in the normal window first, because the command line mode uses whatever settings were last saved.

---

## Files the program creates

All next to the program unless noted.

| File / folder | Purpose |
|---|---|
| `RadioDJ_Butler.ini` | Settings: connection, color theme, list rows, window size, column widths. |
| `Backups\` | Database backups, named `RadioDJ_<database>_Backup_<date>_<time>.sql`. |
| `RadioDJ_Butler_error_log.txt` | Log file. It is trimmed automatically when it grows large. |

**Log folder:** set the `JRR_logpath` environment variable to a folder to have all JRR tools write their logs there. A RAM disk is a good place for it:

```
setx JRR_logpath R:\JRR_temp\Logs\
```

---

## Safety notes

- **Make a backup before you change events or restore anything.** Event edits go straight into the live database.
- **Close RadioDJ before a restore.**
- A **clean restore** erases the database before loading the backup. That is intended, but permanent.
- **Trim JRRun Events** and **Save Event** write to the database. Check the preview and the fields before you confirm.
- Keep your backups somewhere other than the PC that runs RadioDJ. A backup on the same disk is not much help if the disk fails.

---

## Troubleshooting

| Message / symptom | What to check |
|---|---|
| *Access denied* | Wrong username or password. |
| *Unknown database* | Wrong database name. |
| *Can't connect* | Check Host and Port, and that the MySQL/MariaDB service is running. |
| *mysql.exe was not found* | Copy `mysql.exe` and `mysqldump.exe` into the program folder or `C:\JRR_Bin\`. |
| Restore error 1064 (syntax) | The backup file is damaged or comes from a very different server version. Try an older backup. |
| Backup folder errors | The program folder must be writable. Do not install under Program Files. |
| Clicks on a list or button seem to do nothing | If this happens in other programs too, a stuck Windows popup or flyout may be stealing clicks. Restarting `explorer.exe` fixed it once for the author. |
| Event Days or Hours look wrong | Make sure you are running v1.23 or later, which uses RadioDJ's `&0` convention for Sunday and hour 0. |

<img width="1186" height="899" alt="RadioDJ_Butler_22yReXlsYN" src="https://github.com/user-attachments/assets/647d489b-b7b1-4abe-ac81-6a82dfe27096" />

---

## Support and contact

- Questions or support: leave a message on the GitHub release page, or visit <https://github.com/MrPapaya-JRR>.
- RadioDJ.ro forums: user **JackRabbit**.
- If this software helps you, tips are very welcome: <https://ko-fi.com/mrpapaya>

Please be kind. This was done primarily as a learning project for coding GUI-based programs, and ideas for improvement are always welcome.

<img width="1186" height="899" alt="RadioDJ_Butler_JbaNj1sfSy" src="https://github.com/user-attachments/assets/8ff26b9f-18f7-46e2-b0bf-edd9ca0baf37" />

---

## License

© 2025–2026 JackRabbit Radio Software.

Released as freeware. Feel free to use it as you wish, but please don't modify or sell it.
