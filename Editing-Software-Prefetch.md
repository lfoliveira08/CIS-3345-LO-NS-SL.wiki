## 🏃 1. Prefetch Analysis
**Objective:** Determine if video editing software was executed during the relevant time frame.

* [cite_start]**Source Location:** `C:\Windows\Prefetch` [cite: 32]
* **Target Extension:** `.pf`
* **Tools Used:** WinPrefetchView / PECmd

### 🔍 Execution Log
[cite_start]*Per Task 2 & 3: Search for applications like Adobe Premiere or DaVinci Resolve and note execution counts.* [cite: 32, 100]

| Application Name | Executable File | Run Count | Last Run Time (UTC) |
| :--- | :--- | :--- | :--- |
| **Adobe Premiere Pro** | `Adobe Premiere Pro.exe` | *[Insert Count]* | *[Insert Date/Time]* |
| **DaVinci Resolve** | `Resolve.exe` | *[Insert Count]* | *[Insert Date/Time]* |
| **Windows Photos** | `Microsoft.Photos.exe` | *[Insert Count]* | *[Insert Date/Time]* |

**Observation:**
*Does the "Last Run Time" align with the creation date of the meme video?*

---

## 🗝️ 2. UserAssist Registry Analysis
**Objective:** Confirm user interaction with the software via the Registry.

* [cite_start]**Source Hive:** `NTUSER.DAT` (John Smith's User Hive) [cite: 33]
* [cite_start]**Registry Key:** `Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist` [cite: 103]
* [cite_start]**Method:** ROT-13 Decoding [cite: 104]

### 🔓 Decoded Entries
[cite_start]*Per Task 3 & 4: Decode the obfuscated key data to identify video editing programs.* [cite: 104, 105]



| ROT-13 Entry (Raw) | Decoded Program Name | Run Count | Last Execution Date |
| :--- | :--- | :--- | :--- |
| `NqbOr Cern`... | **Adobe Premiere** | *[Insert]* | *[Insert]* |
| `Zvpebfbsg.Cuv`... | **Microsoft.Photos** | *[Insert]* | *[Insert]* |

---

## 🔗 3. Correlation Conclusion
**Hypothesis:** If John Smith created the video at **11:30 AM**, we should see the editing software running immediately prior.

* **Video Creation Time:** `[Insert Time from Video Metadata]`
* **Software Last Run:** `[Insert Time from Prefetch]`

**Verdict:**
* [ ] The timestamps **MATCH** (Software ran just before video creation).
* [ ] The timestamps **DO NOT MATCH**.