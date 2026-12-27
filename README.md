# debian-13-linux-administration-homelab
Debian 13 Linux administration homelab using WSL2, covering SSH, Apache, MariaDB, Bash automation, backup and recovery.
# Debian 13 Linux System Administration Homelab

### Practical Linux Administration, Service Management, Automation, Backup and Recovery

**Author:** Stephen Mikah Makoshi  
**Location:** Enugu, Nigeria  
**Operating System:** Debian GNU/Linux 13 (Trixie)  
**Environment:** Windows Subsystem for Linux 2 (WSL2)  
**Shell:** Bash

---

## 1. Project Overview

This project documents a practical Linux system administration homelab built using Debian GNU/Linux 13 (Trixie) on Windows Subsystem for Linux 2 (WSL2).

The purpose was to develop and demonstrate foundational Linux system administration skills through hands-on exercises involving command-line operations, filesystem management, user and group administration, package management, service configuration, remote access, web server setup, database administration, backup automation and recovery.

The project follows practical learning objectives associated with Linux system administration and LPIC-1 preparation.

## 2. Laboratory Environment

| Component | Configuration |
|---|---|
| Host Operating System | Windows 10 |
| Linux Distribution | Debian GNU/Linux 13 (Trixie) |
| Environment | WSL2 |
| Shell | Bash |
| Web Server | Apache HTTP Server |
| Database Server | MariaDB |
| Remote Access | OpenSSH |
| Automation | Bash scripting and cron |

## 3. Project Objectives

- Practise Linux command-line administration.
- Understand Linux filesystem structure and navigation.
- Manage users, groups and file permissions.
- Install and manage software packages.
- Control services using systemd and systemctl.
- Configure and test SSH connectivity.
- Install and validate an Apache web server.
- Create and manage MariaDB databases.
- Perform database backup and restoration.
- Automate directory backups using Bash.
- Configure cron scheduling and examine execution logs.
- Develop basic system monitoring and troubleshooting skills.

## 4. Practical Activities

### 4.1 Linux Command-Line and Filesystem Administration

Practised directory navigation, file management, command execution and filesystem operations using standard Linux utilities.

### 4.2 User, Group and Permission Management

Worked with Linux users, groups, ownership and file permissions to understand access control and basic account administration.

### 4.3 Package Management

Used APT and DPKG to work with Debian software packages and package administration.

### 4.4 Service Management

Used systemctl to inspect and manage system services, including SSH, Apache and MariaDB.

### 4.5 SSH Configuration and Connectivity

Worked with OpenSSH and tested successful SSH connectivity within the local WSL2 environment.

### 4.6 Apache Web Server

Installed and started Apache, validated its configuration using apache2ctl and tested the local web server using curl.

**Verification result:** Configuration test returned `Syntax OK`, and the local HTTP request returned status `200`.

### 4.7 MariaDB Database Administration

Created and managed demonstration databases, executed SQL operations and worked with sample employee records.

### 4.8 Database Backup and Restoration

Created an SQL backup of the demonstration database and restored it into a separate test database.

Verified the restored sample records against the original database.

### 4.9 Bash Backup Automation

Developed a Bash script to automate the creation of backup archives for a designated lab directory.

Verified the generated backup archives and their contents.

### 4.10 Cron Scheduling

Configured a cron job to schedule the Bash backup script and examined backup execution logs.

**Verification note:** Earlier test executions were recorded successfully. The configured daily 02:00 schedule had not been independently verified at its scheduled execution time when the project report was prepared.

## 5. Key Results

The project produced the following practical outcomes:

- Successful local SSH connectivity.
- Apache service running and configuration validated.
- Successful local HTTP response.
- MariaDB databases created and managed.
- SQL database backup and restoration verified.
- Bash backup automation script developed and tested.
- Cron scheduling configured.
- Screenshots captured to document implementation and verification activities.

## 6. Repository Structure

```text
debian-13-linux-administration-homelab/
│
├── README.md
│
├── report/
│   └── Debian_13_Linux_Homelab_Report.pdf
│
├── screenshots/
│   ├── 01-bash-backup-script.png
│   ├── 02-backup-archives-verification.png
│   ├── 03-backup-archive-contents.png
│   ├── 04-apache-service-status.png
│   ├── 05-apache-configuration-test.png
│   ├── 06-apache-http-response.png
│   ├── 07-ssh-service-status.png
│   ├── 08-ssh-successful-connection.png
│   ├── 09-ssh-login-and-logout.png
│   ├── 10-mariadb-service-status.png
│   ├── 11-mariadb-database-verification.png
│   ├── 12-mariadb-backup-and-restoration-verification.png
│   ├── 13-mariadb-sql-backup-file.png
│   ├── 14-cron-backup-schedule.png
│   ├── 15-cron-service-status.png
│   └── 16-cron-successful-backup-execution-log.png
│
└── scripts/
    └── backup-lab.sh
```

## 7. Skills and Technologies

**Operating System:** Debian GNU/Linux 13

**Linux Administration:** Command-line operations, filesystem management, users, groups, permissions and package management.

**Service Administration:** systemd, systemctl, SSH and Apache.

**Database Administration:** MariaDB, SQL, backup and restoration.

**Automation:** Bash scripting and cron scheduling.

**Testing and Verification:** Service status checks, Apache configuration testing, HTTP response testing, database verification and backup archive inspection.

## 8. Scope and Limitations

This project was conducted in a personal Debian 13 WSL2 learning environment.

It demonstrates foundational Linux administration activities and does not represent production Linux server deployment, public-facing infrastructure administration or management of institutional hospital servers and networks.

SSH and Apache were tested locally. The database contained sample demonstration records.

## 9. Project Documentation and Evidence

The complete project report provides detailed explanations of the implementation activities, verification procedures, screenshots, challenges and lessons learned.

**Project Report:**  
[Debian 13 Linux System Administration Homelab Report (PDF)](https://drive.google.com/file/d/1axsylOFoX859S2NCeL6tnCPAJW3tYFTS/view?usp=sharing)

**Additional Evidence:**  
[Project Screenshots and Evidence Folder](https://drive.google.com/drive/folders/1WiMpyDkE7bIsQMRj63h9_932KYpqmIzK?usp=sharing)

## 10. Author

**Stephen Mikah Makoshi**

Medical Librarian (ICT) | Aspiring Linux System Administrator | Cybersecurity

- LinkedIn: https://www.linkedin.com/in/stephen-mikah-makoshi-a5582521b/
- Portfolio: https://stephenmikahmakoshi.framer.website/

---

*This homelab represents an ongoing practical learning journey in Linux system administration, automation and secure information systems.*
