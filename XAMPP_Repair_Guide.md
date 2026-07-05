# XAMPP Repair Engine: Technical Documentation & Troubleshooting Guide

This document provides a comprehensive technical overview of the **XAMPP Repair Engine** (`Repair-Tool BETA.bat`). It explains the mechanisms behind the repair protocols, common XAMPP errors, and step-by-step restoration flows.

---

## 📋 Table of Contents
1. [Overview](#overview)
2. [Common XAMPP Problems Resolved](#common-xampp-problems-resolved)
3. [Under the Hood: How the Fixes Work](#under-the-hood-how-the-fixes-work)
4. [Detailed Operation Modes](#detailed-operation-modes)
5. [The Reconstruction & Recovery Pipeline](#the-reconstruction--recovery-pipeline)
6. [Precautions & Post-Repair Actions](#precautions--post-repair-actions)

---

## 🔍 Overview

The **XAMPP Repair Engine** is an automated PowerShell-backed command-line utility designed to diagnose and repair broken Apache and MySQL installations in Windows-based XAMPP environments. 

Rather than requiring manual database surgery or a complete reinstallation of XAMPP—which results in data loss—this tool automates recovery steps, isolating corrupt components and safely transplanting user schemas into a fresh database environment.

---

## 🛠️ Common XAMPP Problems Resolved

| Symptom / Error Log | Root Cause | Repair Engine Action |
| :--- | :--- | :--- |
| **"Error: MySQL shutdown unexpectedly."** | Locked process state, corrupt InnoDB log files, or broken Aria transaction records. | Purges stale `.pid` files, resets `aria_log_control`, and recreates transaction log files (`ib_logfile*`). |
| **Port 80/443/3306 Conflict** | Skype, VMware, IIS, or an orphaned MySQL/Apache background process is listening on the required port. | Performs a network interface scan, identifies the conflicting process PID, and forcefully terminates it. |
| **MySQL starts but crashes instantly** | Table corruption, missing InnoDB system tables, or log sequence number (LSN) mismatch in `ibdata1`. | Restores database schemas from backups while preserving the main tablespace (`ibdata1`), or boots in progressive recovery mode. |
| **"Table 'mysql.user' doesn't exist"** | System tables are corrupted or missing from the `mysql` directory. | Re-initializes system databases using default templates from `C:\xampp\mysql\backup`. |
| **Database lagging / table fragmentation** | High volume of writes, deletes, and index fragmentation. | Executes `mysqlcheck --optimize` to rebuild tables, defragment disks, and optimize query speeds. |

---

## ⚙️ Under the Hood: How the Fixes Work

The tool leverages Windows PowerShell commands to execute tasks that are tedious and error-prone when done manually:

### 1. Port Conflict Resolution
The engine scans ports `80`, `443`, and `3306` using `Get-NetTCPConnection`. If a process is detected holding any of these ports:
1. It queries the owning PID.
2. It extracts the process name.
3. It forcefully terminates the process (`Stop-Process -Id $ProcId -Force`) to release the port interface for Apache/MySQL.

### 2. Lock and State File Purging
MySQL uses lock files (`*.pid` for Process ID, `aria_log_control` for Aria engine metadata) to prevent concurrent writes. If MySQL crashes, these files are left behind. The engine purges:
*   `*.pid`: Tells MySQL it is not already running.
*   `aria_log_control`: Cleans up the Aria engine's state.
*   `ib_logfile*`: Forcefully regenerates the InnoDB log system on the next boot, eliminating LSN mismatches.

### 3. Smart Rebuild (System Reconstruction)
This is the core recovery mechanism. If MySQL system tables are corrupted, the engine:
1. Moves the corrupted `mysql/data` folder to a safe quarantine directory under `data_repair_temp`.
2. Copies a clean template from the `mysql/backup` directory (shipped with XAMPP) to form a new `data` folder.
3. Transplants the central InnoDB storage files (`ibdata1`) back into the new `data` folder. This is crucial because `ibdata1` contains the registry and structure for all InnoDB tables.
4. Moves all user-created databases back to the fresh `data` folder, while leaving the clean system databases (`mysql`, `performance_schema`, `phpmyadmin`) in place.

```mermaid
graph TD
    A["Start Advanced Recovery (Option 2)"] --> B["Stop Active Services"]
    B --> C["Kill Conflicting Processes (Ports 80/443/3306)"]
    C --> D["Validate Apache Config Syntax"]
    D --> E["Quarantine Corrupted 'data' Folder"]
    E --> F["Create Clean 'data' Folder from 'backup' Template"]
    F --> G["Transplant InnoDB tablespace (ibdata1)"]
    G --> H["Migrate User Databases (skip system DBs)"]
    H --> I["Purge Lock Files & Temporary Logs"]
    I --> J{"Start MySQL Engine"}
    J -- "Success" --> K["Normal Mode (Read/Write) Active"]
    J -- "Fail" --> L["Engage Emergency Recovery (force_recovery = 1..3)"]
    L --> M{"Is MySQL Online?"}
    M -- "Yes" --> N["Emergency Mode Active (Read-Only) <br/> Export data immediately via phpMyAdmin!"]
    M -- "No" --> O["Fatal Crash - Manual Intervention Required"]
```

---

## 🎮 Detailed Operation Modes

### [1] Quick Repair Protocol
*   **Best for:** Minor startup failures, especially when XAMPP control panel reports MySQL shut down unexpectedly.
*   **What it does:** Stops any orphaned `mysqld`/`httpd` processes, deletes `.pid` and lock files, and deletes log files. It then performs a clean start of the MySQL service.
*   **Data Impact:** **Zero.** No database tables are modified.

### [2] Advanced System Recovery (Smart Rebuild)
*   **Best for:** Persistent crashes, corrupted system tables, or when Quick Repair fails.
*   **What it does:** Isolates the system, runs diagnostics, backups the data, replaces system databases with clean templates, and restores your user databases along with the `ibdata1` shared tablespace.
*   **Data Impact:** **Low Risk.** User databases are migrated safely, but the system `mysql` schema is reset.

### [3] Optimize Database Tables
*   **Best for:** Database slow-downs, minor table corruptions, or reclaiming disk space.
*   **What it does:** Boots MySQL and runs `mysqlcheck.exe` with `--auto-repair`, `--optimize`, and `--force` flags across all databases.
*   **Data Impact:** **Safe.** Standard indexing and defragmentation.

### [4] Data Preservation
*   **Best for:** Safety checks before performing manual configuration edits.
*   **What it does:** Creates a timestamped, duplicate copy of your entire `data` directory (e.g., `data_backup_20260705_170000`).
*   **Data Impact:** **None.** Only creates a copy.

### [5] Heuristic Log Analysis
*   **Best for:** Diagnosing unknown crash loops.
*   **What it does:** Extracts the last 15 lines of `mysql_error.log` and highlights errors in red for quick visual debugging.

### [6] EMERGENCY FACTORY RESET
*   **Best for:** Destructive resets, starting fresh, or when your database state is completely unsalvageable.
*   **What it does:** Moves the current data directory to a crash backup folder and copies a clean factory state from `backup`. Removes emergency flags from `my.ini`.
*   **Data Impact:** **High.** Deletes your current databases (they are backed up to a temporary quarantine first, but are removed from the active XAMPP path).

---

## 🚨 Emergency Recovery Modes (innodb_force_recovery)

If MySQL fails to boot after rebuilding, the engine initiates a progressive recovery attempt by appending `innodb_force_recovery = Level` (from levels 1 to 3) to `my.ini`.

> [!WARNING]
> When Emergency Recovery Mode is active:
> 1. The database is mounted in **Read-Only** mode.
> 2. You **must immediately export** your databases using phpMyAdmin or `mysqldump` to `.sql` files.
> 3. After exporting your data, perform an **Emergency Factory Reset (Option 6)** or re-install XAMPP, and import your SQL files.
> 4. Ensure you remove the `innodb_force_recovery` line from `my.ini` to allow normal write operations.

---

## ⚠️ Precautions & Post-Repair Actions

### Administrator Privileges
The script must be run by right-clicking and selecting **Run as Administrator**. Without this, PowerShell cannot terminate conflicting processes, stop Windows services, or copy protected files inside `C:\xampp`.

### Root Password Reset
When performing **Advanced System Recovery (Option 2)** or **Emergency Factory Reset (Option 6)**, the `mysql` user database is replaced with the factory template.
*   The MySQL **root** password will be reset to **empty** (no password).
*   If your local website (e.g., WordPress, Laravel) config files (`config.php`, `.env`) contain a MySQL password, you must either reset the root password to match, or update your config files to have an empty password.

### Stale Processes
Always verify that you do not have another SQL instance (like stand-alone MySQL, MariaDB, or PostgreSQL) running on port `3306` outside of XAMPP, as this will prevent XAMPP MySQL from launching.
