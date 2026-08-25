# RadioDJ Butler
> **RadioDJ Database Maintenance Utility**

RadioDJ Butler is a friendly helper program designed to keep your RadioDJ database running smoothly. Think of it as a maintenance crew for your radio automation software! It helps you back up your database, optimize performance, and keep everything in tip-top shape.

---

## Table of Contents
- [Getting Started](#getting-started)
- [What Does Each Button Do?](#what-does-each-button-do)
- [Making Regular Backups](#making-regular-backups)
- [Command Line Options (Advanced)](#command-line-options-for-advanced-users)
- [Tips & Best Practices](#tips--best-practices)
- [Where Are My Backups?](#where-are-my-backups)
- [Troubleshooting](#troubleshooting)
- [Contact & Support](#contact--support)
- [About This Program](#about-this-program)
- [Changelog / Version History](#changelog--version-history)

---

## Getting Started

### 1. First Time Setup
1. Run `RadioDJ_Butler.exe`
2. Click on the **DB Config** tab
3. Enter your database information (see below)
4. Click **Save Config** to remember your settings

### 2. Database Configuration
Most RadioDJ users can use these default settings:

| Setting | Default Value | Description / Note |
| :--- | :--- | :--- |
| **Host** | `localhost` | Can also be an IP address (e.g., `192.168.1.47`) |
| **Port** | `3306` | Standard MySQL/MariaDB port |
| **Database** | `radiodjv3` | Or your specific database name |
| **Username** | `root` | Database user account |
| **Password** | *(your password)* | Your database password |

*If you're not sure about your database name, check your RadioDJ settings!*

### 3. Test Your Connection
1. Go to the **Main** tab
2. Click **Test Connection**
3. If successful, you're ready to go!

---

## What Does Each Button Do?

### Main Tab
* **TEST CONNECTION**  
  Verifies that RadioDJ Butler can talk to your database. *Always run this first before using other features!*
* **CHECK**  
  Examines your songs table to make sure everything is healthy. Like a doctor's checkup for your music database!
* **ANALYZE**  
  Updates statistics about your database to help it run faster. Think of it as tuning up your engine.
* **BACKUP**  
  Creates a complete snapshot of your database and saves it in the `Backups` folder. This is your safety net! Backups are automatically named with the date and time so you'll never lose track.
* **OPTIMIZE**  
  Cleans up and reorganizes all your database tables for better performance. Like defragmenting your hard drive, but for your database!

### Events Tab
* **REFRESH EVENTS**  
  Extracts a complete list of RadioDJ Events along with their ID number. The ID number can be used with `JRR_RadioDJ_REST_helper` to remotely start events.

---

## Making Regular Backups

The most important feature is **BACKUP**! Here's how to stay safe:

### 1. Manual Backup
1. Open RadioDJ Butler.
2. Click **Test Connection** to make sure everything is working.
3. Click **Backup**.
4. Wait for the green success message.
5. Your backup is saved in the `Backups` folder!

### 2. Automatic Backup (Advanced)
You can schedule automatic backups using Windows Task Scheduler or RadioDJ's event system:

```cmd
RadioDJ_Butler.exe -backup
```

This runs a backup without opening the main window—great for overnight or weekly maintenance!

---

## Command Line Options (For Advanced Users)

If you want to automate tasks, you can run RadioDJ Butler from the command line or a batch file:

| Command | Action |
| :--- | :--- |
| `RadioDJ_Butler.exe -backup` | Creates a database backup in the background |
| `RadioDJ_Butler.exe -optimize` | Optimizes all database tables in the background |

*These commands run in the background and automatically use your saved configuration.*

---

## Tips & Best Practices

- :white_check_mark: **Always test your connection** before running maintenance tasks.
- :white_check_mark: **Make backups regularly** — daily or weekly is recommended.
- :white_check_mark: **Keep your old backups** for at least a month, just in case.
- :white_check_mark: **Run OPTIMIZE once a week** to keep things running smoothly.
- :white_check_mark: **Don't panic!** If something goes wrong, your backups are safely stored in the `Backups` folder.

> **Note:** The program automatically resizes to fit your screen and remembers your window size for next time. Only one copy can run at a time to prevent conflicting operations.

---

## Where Are My Backups?

Backups are stored in a folder called `Backups` located in the same directory as `RadioDJ_Butler.exe`. Each backup file includes the date and time in its filename, for example:

```text
RadioDJ_radiodj20341_Backup_2025-12-03_14-30-45.sql
```

---

## Troubleshooting

| Issue | Solution |
| :--- | :--- |
| **"mysql.exe not found" error** | RadioDJ Butler uses `mysql.exe` to complete its tasks. It is included in the **MariaDB** software used by most RadioDJ operators. If you use Oracle MySQL, it should locate it and function the same. |
| **Connection test fails** | Double-check your database settings in the **DB Config** tab. Make sure RadioDJ is installed and the database name matches your setup. |
| **Backup file is empty** | Check that your username and password are correct. |

---

## Contact & Support

RadioDJ Butler was created by **MrPapaya** for the RadioDJ community.

- **GitHub:** [https://github.com/MrPapaya-JRR](https://github.com/MrPapaya-JRR) *(Leave questions or bug reports on the release page)*
- **Ko-Fi:** [https://ko-fi.com/mrpapaya](https://ko-fi.com/mrpapaya) *(If this software helps you, consider leaving a tip!)*
- **RadioDJ Forums:** Find MrPapaya as **'JackRabbit'** at [RadioDJ.ro](https://www.radiodj.ro)

> **License:** This is free software — use it however you like! Just don't modify or sell it.

---

## About This Program

RadioDJ Butler started as a simple batch file and grew into this handy tool. It's designed to make database maintenance easy for everyone, whether you're a tech wizard or just someone who wants their radio station to run smoothly.

**RadioDJ ForEver!**

*© 2025 JackRabbit Radio Software — Released as FreeWare*

---

## Changelog / Version History

- **v1.00** — Initial version based on `RadioDJ_SQLEventTrackLoader_v1.23` skeleton structure.
- **v1.01** — Fixed event loop. Trying to get main window to open.
- **v1.02** — Added debugging to main loop. Fixed issue where gadget ID was not stored.
- **v1.03** — Fixed overlooked saving of password to the `.ini` file; added diagnostics to main buttons.
- **v1.04** — Switched to `RunProgramOutput()` for all launches of `.exe`.
- **v1.05** — Fixed issue where backup database file was not being copied correctly.
- **v1.06** — Implemented command line routines.
- **v1.07** — Fixed issue where database variables were not loaded into gadgets during CLI mode.
- **v1.08** — Added better Mutex routine (brings window to foreground if found, otherwise shows a requester).
- **v1.09** — Added standard window control buttons.
- **v1.10** — Changed basic button tab system to a modern tabbed window.
- **v1.11** — Set minimum window size to starting value, saved window size to `.ini`, and ensured proper gadget resizing.
- **v1.12** — Replaced `JRR_LogError()` with `JrrLogger()`. Environment variable `JRR_logpath` can now be set to a folder path (RAMdisk recommended).  
  - Command Line usage:  
    ```cmd
    setx JRR_logpath R:\JRR_temp\Logs\
    set  JRR_logpath=R:\JRR_temp\Logs\
    ```
- **v1.13** — Added tab to display Events and ID numbers from the database for use with `JRR_RadioDJ_REST_helper`. Changed default password from null to `CHANGEME`. Using monospaced Consolas font for all GUI text.
- **v1.14** — Fixed false "successful" reports when DB credentials are wrong. Replaced fragile substring checks with `IsMySQLError()`. Enhanced backup size checks and table optimization validation. Added live Connection Status indicator on DB Config tab.
- **v1.15** — **BUGFIX:** Removed the `"cmd /C ... 2>&1"` wrapper added in v1.14 which double-quoted the command line and broke `mysql`/`mysqldump` calls. Restored original execution format with `IsMySQLError()` detection.
- **v1.16** — **BUGFIX:** Fixed issue where `Trim()` did not strip CR/LF, causing connection test failures on successful outputs. Added `CleanOutput()` to strip CR, LF, spaces, and tabs.
- **v1.17** — **BUGFIX:** Corrected `Trim()` single-character parameter handling inside `CleanOutput()` by looping single-character trims (space, tab, CR, LF) until clean. Properly handles trailing CR, LF, or CR+LF combinations.
