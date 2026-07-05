# XAMPP Repair Engine

An automated PowerShell-backed CLI utility designed to diagnose, isolate, and repair corrupted XAMPP MySQL/Apache installations on Windows. It fixes common startup crashes, resolves port conflicts, and optimizes database performance safely.

---

## 📖 Complete Documentation

A comprehensive guide explaining the internal mechanics, port resolution, system restoration, and recovery modes can be found in the [XAMPP Repair Guide](XAMPP_Repair_Guide.md).

---

## 🚀 Features

*   **Quick Repair Protocol:** Instantly purges locked `.pid` files, corrupt `aria_log_control` files, and mismatched `ib_logfile*` logs to clear process hangs.
*   **Advanced System Recovery (Smart Rebuild):** 
    *   **Port Conflict Scan & Kill:** Scans ports 80, 443, and 3306, automatically killing conflicting process threads (Skype, VMware, orphaned processes).
    *   **Tablespace Transplantation:** Replaces corrupted system databases (`mysql`, `performance_schema`, `phpmyadmin`) from XAMPP templates while preserving your main `ibdata1` shared tablespace.
    *   **Progressive Safe Boot:** If rebuild fails, injects `innodb_force_recovery` modes (1 to 3) to launch MySQL in Read-Only mode so you can export databases via phpMyAdmin.
*   **Table Optimization:** Runs `mysqlcheck` automatically to repair, defragment, and optimize all active schemas.
*   **Data Preservation & Factory Reset:** Create manual snapshots of the data folder at any time or execute a fresh factory reset state when files are unsalvageable.

## 🛠️ Menu Selection Overview

1.  **Quick Repair Protocol (Cache/Lock Purge):** Wipes locks and temporary logs. Databases are left untouched.
2.  **Advanced System Recovery (Deep Clean + Rebuild):** Rebuilds system databases and imports user schemas. *Note: Resets root password to blank (no password).*
3.  **Optimize Database Tables (Defrag/Repair):** Runs database checks and table optimizations.
4.  **Data Preservation (Manual Snapshot):** Safely backs up the `mysql/data` folder to a timestamped folder.
5.  **Heuristic Log Analysis (Error Stream):** Displays colored log outputs from `mysql_error.log`.
6.  **EMERGENCY FACTORY RESET:** Performs a clean restore from default XAMPP backups. Wipes current databases (creates quarantine first).
7.  **Terminate Session:** Safely exits the session.

## ⚠️ Requirements & Execution

1.  **Place the Script:** Place `Repair-Tool BETA.bat` in your project folder (expects default XAMPP at `C:\xampp`).
2.  **Run as Administrator:** Right-click `Repair-Tool BETA.bat` and select **Run as Administrator** (required for process isolation and stopping service threads).

