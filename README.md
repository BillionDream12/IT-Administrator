# Windows SysAdmin Toolkit & Organization System Administrator Dashboard

A collection of Windows command-line scripts (Batch/PowerShell) for auditing, monitoring and administering a Windows machine and devices on its network. Everything is run from a terminal, and results are saved as reports in `C:\ITAutomation\Reports`.

---

## 1. About the Project

This mini project is a set of IT-automation scripts that give a system administrator a fast, repeatable view of a Windows computer's health, network exposure and security posture, without needing to click through many Windows tools.

The project has two parts.

**A. Standalone auditing scripts** (folder: `ITAdministrator\Mini_Project-Scripts\System-Auditing-Scripts`)

| Script | What it does |
|---|---|
| `02_port_process_auditor` | Scans all listening TCP ports and maps each one to its Process ID (PID) and process name (e.g. `svchost.exe`, `lsass.exe`, `System`). |
| `admin_menu2check-active-network` (*Windows SysAdmin Toolkit*) | Menu-driven tool: **1** Flush DNS Cache, **2** Check Active Network Connections (ESTABLISHED sessions with owning PID), **3** Clean Temp Files, **4** Exit. |
| `audit` (*Windows System Performance Audit*) | 8-step audit: system info, running processes, disk capacity, memory, CPU sampling, uptime, threshold checks, then exports a `.txt` report and a `.csv` metrics file. |
| `browser_extension_auditor` | Lists the IDs of every installed Chromium/Edge extension so they can be checked for malicious ones (e.g. Web3 wallet drainers) against the Chrome Web Store. |
| `health_monitor` | Health check of logical disk free space and critical services (DHCP, DNS, etc.). |
| `sys_Info` (*System Reconnaissance Tool*) | Prints computer name, current user, OS architecture and the full IPv4 network configuration (address, mask, gateway). |
| `Windows-Event-Log-Brute-Force-Detector` | Parses the Security Event Log for **Event ID 4625** (failed logon) to detect password-spraying or brute-force attempts. |

**B. Organization System Administrator Dashboard** (runs in an elevated PowerShell window)

A master dashboard that combines the checks above into one menu:

- System Performance Audit (OS, disk, memory, CPU, top 10 memory-consuming processes)
- Admin Network Configuration analysis (admin IP, interface, ARP/neighbour table)
- Critical Infrastructure Services check (DHCP, DNS Client, Event Log, Server, Workstation, WinRM, Windows Update) plus system errors from the last 24 hours
- Remote device menu: port check (22, 80, 443, 445, 3389, 5985), remote hardware/OS/disk query, remote restart, change target device
- Master **HTML dashboard report** (OS, CPU, disk storage and operations log)
- **Administrator Operations Log**, a timestamped record of every action taken (dashboard launched/closed, audits run, port scans, remote queries)

---

## 2. Objectives

1. **Automate routine administration**, such as flushing DNS, cleaning temp files and collecting system information, so these tasks are fast and consistent.
2. **Assess system performance and health** (disk, memory, CPU, uptime, critical services, recent system errors) and flag values that cross thresholds.
3. **Map the network attack surface** by identifying which processes are listening on which ports and which processes hold active outbound connections.
4. **Detect security threats**: failed-logon bursts (brute force / password spraying) and suspicious browser extensions.
5. **Support remote administration** by checking open management ports on another device and querying its hardware, OS and disk details.
6. **Keep an audit trail**: every dashboard action is logged with a timestamp, and every audit is saved as a TXT/CSV/HTML report for later review.
7. **Learn and demonstrate** Windows scripting, networking and security-auditing fundamentals.

---

## 3. Implementation Steps

### 3.1 Requirements

- Windows 10/11 (tested on Windows 11 Pro, AMD64)
- PowerShell and Command Prompt
- **Administrator privileges** (needed for Security log access, remote restart, service queries)
- Output folder `C:\ITAutomation\Reports` (create it if it does not exist)
- For remote actions: network access to the target and WinRM configured on it

### 3.2 Setup

1. Copy the project to your machine, for example:
   `C:\Users\<user>\Downloads\ITAdministrator\Mini_Project-Scripts\System-Auditing-Scripts`
2. Create the report folder:
   ```powershell
   New-Item -ItemType Directory -Path C:\ITAutomation\Reports -Force
   ```
3. Open **PowerShell as Administrator** and move into the scripts folder:
   ```powershell
   cd C:\Users\<user>\Downloads\ITAdministrator\Mini_Project-Scripts\System-Auditing-Scripts
   ```

### 3.3 Running and testing each script

| Step | Command | What to expect (observed during testing) |
|---|---|---|
| 1 | `.\02_port_process_auditor` | List of listening TCP ports with PID and process, e.g. 135 → `svchost.exe`, 445 → `System`, 49664 → `lsass.exe`, plus VMware, Spotify, ExpressVPN and Adobe services. |
| 2 | `.\admin_menu2check-active-network`, then option `2` | Table of ESTABLISHED connections (local address, remote address, state, PID). Most outbound traffic is to port 443. |
| 3 | `.\audit` | Runs 8 steps, then prints the paths of the generated `..._Performance_<date>.txt` and `..._Metrics_<date>.csv` files. |
| 4 | `.\browser_extension_auditor` | Prints extension IDs (5 IDs plus a `Temp` folder in the test). |
| 5 | `.\health_monitor_script` | Disk and service health checks (see known issues below). |
| 6 | `.\sys_Info` | Computer name `DESKTOP-I2B5D3I`, architecture AMD64, and three IPv4 interfaces (192.168.164.1, 192.168.43.1, 192.168.100.90 with gateway 192.168.100.1). |
| 7 | `.\Windows-Event-Log-Brute-Force-Detector` | Queries the Security log for Event ID 4625 and reports recent failed logons. |
| 8 | Launch the **Organization System Administrator Dashboard** | Menu with the audit, network, services, remote, HTML-report and log options described above. |

### 3.4 How each part works (summary)

- **Port-to-process mapping:** combines `netstat -ano` output (local address, port, PID) with the process list (`tasklist`) so each PID is translated into a process name.
- **Active connections:** filters `netstat -ano` for `ESTABLISHED` entries.
- **Performance audit:** gathers data with `systeminfo`, `tasklist`, `wmic`/CIM, writes a text report and exports metrics to CSV with a timestamped filename (`<HOSTNAME>_Performance_YYYYMMDD_HHMMSS.txt`).
- **Extension auditor:** reads the extension folders under the Chrome/Edge `User Data\Default\Extensions` profile directory. Each folder name is the extension ID.
- **Brute-force detector:** reads the Security log and filters for Event ID 4625.
- **Network analysis:** shows the admin IP and interface (e.g. 192.168.43.1 on VMware VMnet8) and the neighbour (ARP) table, where `Reachable` hosts are live and `Stale` entries are old.
- **Services and errors check:** lists service state and the last 24 hours of System log errors.
- **Remote actions:** TCP port tests against the target and PowerShell remoting (WinRM) for hardware/OS/disk queries.
- **Logging:** each action appends a line such as `[02/12/2026 21:34:29.99] Executed System Performance Audit` to the operations log.

### 3.5 Test findings and known issues

These came out of testing and should be fixed or understood before relying on the output.

| # | Observation | Cause / meaning |
|---|---|---|
| 1 | Errors like `'Uptime' is not recognized`, `'CPU...' is not recognized`, `'Log' is not recognized`, `'Scanning'`, `'Device'`, `'Recent'`, `'System'`, `'Logged-In'` are not recognized | An unescaped `&` inside an `echo` line (e.g. `echo Checking Memory & CPU...`) makes Batch treat the text after `&` as a new command. Fix: write `^&` or replace with the word "and". |
| 2 | `[2/3] Checking Critical Service Status (DHCP` breaks, and "The system cannot find the path specified" repeats | A `)` or `&` inside text within a parenthesised block ends the block early. Escape as `^)` and `^&`, and quote or check paths such as the log and report folders. |
| 3 | HTML dashboard displays raw CSS and `^^^` characters instead of a styled page | The `^` escape characters were written into the file (over-escaped `<` and `>`). Escape once only, or build the HTML with PowerShell (`ConvertTo-Html` / here-strings). |
| 4 | `sys_Info` shows `Current User : Default` followed by an empty `Current User :` line | The username line is printed twice, and the second variable is empty. |
| 5 | Browser Extension Auditor prints `ECHO is off.` and lists an ID named `Temp` | An empty variable is echoed without a guard; use `echo.`. `Temp` is Chrome's temporary folder, not an extension, and should be skipped. |
| 6 | Port check on 192.168.100.203 returns `False` for ports 22, 80, 443, 445, 3389 and 5985 | The ports are closed or filtered by a firewall, or the host is offline. |
| 7 | Remote query fails with WinRM `ServerNotTrusted` error | The target is not domain-joined, so it must be added to `TrustedHosts` or reached over HTTPS. |
| 8 | Brute-force detector stops at "Querying Security Logs..." without printing results | Either no 4625 events exist, or results are not being printed. Add an explicit "No failed logons found" message. |
| 9 | Dashboard reports `WinRM` and `Windows Update` as **Stopped** | Informational. WinRM must be running for remote queries. |
| 10 | Repeated Event ID **4102** (`iaStorAC`) "Smart event occurred on disk" errors, and Event ID **1795** (TPM-WMI, Secure Boot KEK 2023 update failed) | The first points to a possible failing disk, the second to a Secure Boot certificate update issue on Dell firmware 1.41.3. |
| 11 | Disk C: has 37.99 GB free of 475.95 GB (about 8%) | Low free space, which would trip a disk threshold. |

---

## 4. Recommendations for Use

**Safety and permissions**
1. Run the scripts only on systems you own or are **authorised** to administer. Port scans and remote queries against other devices without permission may be illegal or breach policy.
2. Run from an **elevated** (Administrator) session. Several checks, including the Security log, services and remote restart, fail or return partial data otherwise.
3. Use the **remote restart** option with care. Add a confirmation prompt (`Are you sure? Y/N`) before restarting any device.

**Fixing the scripts**
4. Fix the `&` and `)` escaping problems listed in section 3.5 first. They make the audit, health monitor and dashboard skip steps silently. Better, migrate the logic to pure PowerShell, which avoids Batch escaping issues.
5. Quote all paths (`"C:\ITAutomation\Reports"`) and create the folder automatically if it is missing.
6. Fix the HTML report generator so the dashboard renders properly, and add the services, network and error sections to it.
7. Add clear messages when a check finds nothing (for example "No failed logons found") so a blank screen is not mistaken for a hang.

**Interpreting results**
8. **Open ports:** ports 135 and 445 listen on all interfaces. On untrusted networks, restrict them with Windows Firewall. Check any unfamiliar listener (e.g. `LMS.exe` on 623/16992 is Intel Management Engine software; verify it is expected and kept up to date).
9. **Outbound connections:** look up unfamiliar remote IPs and non-standard ports (e.g. `47.254.175.167:11111` owned by PID 24368, `wpscloudsvr.exe`) before deciding whether they are legitimate. Matching a PID to a process name is the first step, not proof of safety.
10. **Extensions:** compare each extension ID with the Chrome Web Store, and remove any you do not recognise. Pay special attention to wallet or Web3 extensions.
11. **Disk health:** investigate the repeated `iaStorAC` SMART events promptly. Back up important data and check the drive with the manufacturer's diagnostics.
12. **Disk space:** free up space on C: (Toolkit option 3, Clean Temp Files, helps) and set a warning threshold near 15% free.
13. **Failed logons:** run the brute-force detector regularly. Many 4625 events from one account or IP in a short window should be investigated and followed by account lockout policy and strong passwords. Make sure *Audit Logon* failure auditing is enabled, otherwise Event 4625 is never recorded.
14. **Remote management:** prefer WinRM over HTTPS, or add only specific trusted hosts to `TrustedHosts`. Do not set it to `*` permanently.

**Operations**
15. Run the performance audit on a schedule (Task Scheduler) and keep CSV files to compare trends over time.
16. Review the Administrator Operations Log after each session, and archive old reports from `C:\ITAutomation\Reports`.
17. Keep Windows, firmware and drivers updated. Windows Update showed as stopped during testing, so confirm it is running when updates are due.
18. Keep a copy of the scripts under version control (e.g. Git) and document any change you make.

---

*Author: ______________ &nbsp;|&nbsp; Tested on: DESKTOP-I2B5D3I (Windows 11 Pro) &nbsp;|&nbsp; Date: 02 December 2026*
