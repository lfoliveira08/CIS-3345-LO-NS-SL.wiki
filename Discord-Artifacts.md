## 📍 1. Acquisition & Chain of Custody
[cite_start]**Objective:** Locate and extract the Discord database files[cite: 60].

### Evidence Source
* [cite_start]**Target Directory:** `C:\Users\John Smith\AppData\Roaming\Discord\` [cite: 61]
* [cite_start]**Key Files:** `messages.db` (or similar SQLite files containing chat history) [cite: 14, 62]



### Extraction Log
[cite_start]*In accordance with Task 3 & 4, files have been copied to the `/evidence/` folder and hashed.* [cite: 63, 64]

| File Name | Original Path | SHA-256 Hash | Extracted By |
| :--- | :--- | :--- | :--- |
| `messages.db` | `...\AppData\Roaming\Discord\Cache` | `[INSERT HASH HERE]` | Seth |
| `activity.log` | `...\AppData\Roaming\Discord\Local Storage` | `[INSERT HASH HERE]` | Seth |

---

## 🕵️‍♂️ 2. Analysis Methodology
[cite_start]**Objective:** Query the database for threats against "Jane Doe"[cite: 65].

**Tools Used:**
* [cite_start]**DB Browser for SQLite** [cite: 15, 66]

### 🔍 SQL Query Construction
[cite_start]*Per Task 2 & 3: Filtering for John Smith's ID and the relevant date range (October 2025).* [cite: 67, 68]

```sql
SELECT * FROM messages
WHERE author_id = 'JOHN_SMITH_USER_ID'
AND timestamp BETWEEN '2025-10-01' AND '2025-10-31'
ORDER BY timestamp ASC;