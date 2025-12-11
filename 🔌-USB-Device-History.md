> **User Story:** "As a forensic investigator, I want to analyze the Windows Registry to determine if the 'meme' video was transferred to an external drive."

## 🧠 Registry Hive: SYSTEM
[cite_start]**Path:** `SYSTEM\CurrentControlSet\Enum\USBSTOR` [cite: 126]

**Objective:** Identify all connected devices.

| Vendor | Product | Serial Number | Last Connected |
| :--- | :--- | :--- | :--- |
| SanDisk | Cruzer Blade | `4C53000...` | 2025-10-20 |
| Kingston | DataTraveler | `2008012...` | 2025-09-15 |

## 👤 Registry Hive: NTUSER.DAT
**Path:** `Software\Microsoft\Windows\CurrentVersion\Explorer\MountPoints2`
[cite_start]**Key:** `MountedDevices` [cite: 129]

**Objective:** Link the device to John Smith's specific user account.

| Drive Letter | Volume GUID | Linked Serial Number |
| :--- | :--- | :--- |
| E: | `7b2b6...` | `4C53000...` (SanDisk) |

## 🔗 Correlation Findings
* **Conclusion:** The SanDisk Cruzer (Serial `4C53...`) was connected to the system as Drive E: on October 20th.

---
**Status:** 🟡 In Progress / 🟢 Complete