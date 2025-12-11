## 🎯 1. Target Artifact Definition
**Objective:** Recover the specific video file used in the harassment.

* [cite_start]**File Types to Target:** `.mp4`, `.mov`, `.avi` [cite: 26]
* [cite_start]**Search Location:** Unallocated Space (Deleted files) & Active File System [cite: 26]
* [cite_start]**Search Method:** File Carving & Cryptographic Hash Search 

---

## 🕵️‍♂️ 2. Search Methodology

### A. Search by Hash (Issue 2)
[cite_start]*Per Task 1 & 2: If the video hash was provided in the complaint, we use it to scan the entire image instantly.* [cite: 86, 87]

**Input Hash (from Complaint):**
`[INSERT SHA-256 HASH IF PROVIDED]`

| Search Tool | Hash Algorithm | Result | Location Found |
| :--- | :--- | :--- | :--- |
| Autopsy / FTK | SHA-256 | ❌ No Match / ✅ Match | `[e.g., C:\Users\John\Downloads]` |

### B. File Carving (Issue 1)
[cite_start]*Per Task 1: Since the user may have deleted the file, we run a carver on unallocated space.* [cite: 82]

[cite_start]**Tool Used:** Scalpel or Foremost [cite: 26]
**Configuration:**
* [cite_start]**Target Signatures:** Video Headers/Footers (e.g., `ftyp`, `moov`) [cite: 83]
* **Source:** Disk Image Unallocated Space



**Carving Log:**

| Carved File ID | Extension | Size | Visual Verification (Is it the meme?) |
| :--- | :--- | :--- | :--- |
| `0001-001.mp4` | `.mp4` | 14 MB | ❌ No (Generic video) |
| `0002-045.mov` | `.mov` | 22 MB | ✅ **YES (Matches description)** |

---

## 📸 3. Visual Verification
[cite_start]*Per Task 3: Review the carved files to identify the "meme" video.* [cite: 84]

**Confirmed File:** `[Insert Filename, e.g., carved_video_2.mov]`

**Screenshot of Video Content:**
*[Insert Screenshot of the video player here]*

**Action:**
* [ ] Extracted to Evidence Folder
* [ ] Hashed for Chain of Custody
* [ ] Proceed to [Video Metadata](Video-Metadata) for timestamp analysis