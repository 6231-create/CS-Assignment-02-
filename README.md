# 🐧 Linux Shell Assignment

## 📘 Project Overview
This repository contains three functional **Bash scripts** that demonstrate essential Linux automation tasks.  
Each script follows good scripting practices, including:
- Clear comments and meaningful variable names  
- Proper logging and timestamping  
- Error handling for robustness
- These scripts were developed as part of **Assignment 02 – Shell Script Development**.

---

## 📂 Repository Contents

| File / Folder | Description |
|----------------|-------------|
| `/scripts/` | Folder containing all executable Bash scripts. |
| `backup.sh` | Creates a timestamped backup of a specified directory and logs the operation. |
| `monitoring.sh` | Monitors and logs CPU and memory usage at regular intervals. |
| `download.sh` | Downloads a file from the internet and stores it in a predefined directory. |
| `README.md` | Project documentation and usage instructions. |
| `/screenshots/` | Folder containing screenshots of the scripts being executed. |

---
Step 1: Give Execute Permission**
Before running any script, make it executable:
chmod +x scriptname.sh
Step 2: Execute the Script  ./scriptname.sh
Example: ./backup_dir.sh
Script Descriptions
1. backup_dir.sh
A script that creates a timestamped backup of a selected directory.
Features:
Creates a backup folder automatically
Appends the current date & time to the backup filename
Useful for protecting important data
2. monitor_usage.sh
A system monitoring script that logs CPU and memory usage every few seconds.
Features:
Logs output to a .log file
Monitors real-time resource usage
Helps in performance analysis and debugging
3. auto_download.sh
A script that downloads a file automatically from the internet (GitHub RAW link or any valid URL).
Features:
Saves the downloaded file into the Downloads directory
Useful for automated fetching of documents, scripts, etc.
Works with any file that has a direct download link
## 👨‍💻 Author
Name: Sneha Kumari  
Date: 17 November 2025  
Course/Task: Linux Shell Scripting Assignment – 02
