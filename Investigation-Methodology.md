# 🔍 Investigation Methodology

## 🛠️ Forensic Tools Used
The following tools are utilized to analyze the disk image:

| Tool | Purpose | Milestone |
| :--- | :--- | :--- |
| **Autopsy** | General disk image analysis and timeline generation. | All |
| **DB Browser for SQLite** | Parsing Discord `.db` files for chat logs. | 1 |
| **Scalpel** | File carving to recover deleted video files from unallocated space. | 2 |
| **ExifTool** | Extracting metadata (timestamps, device info) from video files. | 2 |
| **Registry Viewer** | Analyzing `NTUSER.DAT` and `SYSTEM` hives for USB history. | 4 |

## 📜 Standard Operating Procedures (SOPs)

### 1. Evidence Handling
* All extraction is done on a **write-blocked** forensic image.
* Original evidence files are never modified.
* Hashes (SHA-256) are calculated immediately upon extraction.

### 2. Timeline Analysis
* Timestamps are normalized to **UTC** to ensure consistency across artifacts.