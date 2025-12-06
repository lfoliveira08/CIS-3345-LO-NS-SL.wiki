# 🕵️ Digital Forensics Investigation Backlog

**Project:** CIS-3345-LO-NS-SL  
**Status:** 🟡 In Progress  
**Team:** Luis (LO), Nicholas (NS), Seth (SL)

---

## 🚩 Milestone 1: Chat Application Artifacts

### 📖 User Story: Discord Analysis
> "As a forensic investigator, I want to recover all chat logs from Discord so that I can find messages containing insults and threats directed at Jane Doe."

#### Issue: Locate and Extract Discord Data
- [ ] **Navigate to Discord Directory**: Navigate to the `C:\Users\John Smith\AppData\Roaming\Discord\` directory within the disk image. **(@Luis)**
- [ ] **Identify Database Files**: Identify and copy the core SQLite database files (`.db` extension). **(@Luis)**
- [ ] **Create Evidence Directory**: Create a new sub-directory in the `/evidence/` folder of the GitHub repository. **(@Nicholas)**
- [ ] **Document Hashes**: Document the exact file paths and cryptographic hashes of the extracted files in the Wiki. **(@Nicholas)**

#### Issue: Analyze Discord Databases

- [ ] **Open Database Files**: Open the copied database files using a SQLite browser tool. **(@Seth)**
- [ ] **Query User Messages**: Run an SQL query to retrieve all messages sent/received by John Smith's user ID. **(@Seth)**
- [ ] **Filter by Date**: Filter query results by the specified date range (early to late October 2025). **(@Seth)**
- [ ] **Filter by Keywords**: Filter results for keywords (insults, threats, Jane Doe). **(@Seth)**
- [ ] **Export Results**: Export the final filtered results as a `.csv` file for the report. **(@Nicholas)**

### 📖 User Story: Steam Analysis
> "As a forensic investigator, I want to recover chat logs from Steam so that I can identify any communications related to the harassment."

#### Issue: Recover Steam Chat Logs
- [ ] **Search Steam Directory**: Search the disk image for `\Steam\userdata\`. **(@Luis)**
- [ ] **Locate User Logs**: Locate John Smith's ID folder and log files. **(@Luis)**
- [ ] **Copy Log Files**: Copy chat log files to the evidence directory. **(@Luis)**

#### Issue: Review Steam Logs for Keywords
- [ ] **Open Logs**: Open recovered chat logs with a text editor. **(@Seth)**
- [ ] **Find Keywords**: Use "find" to search for relevant complaint keywords. **(@Seth)**
- [ ] **Screenshot Evidence**: Take screenshots of incriminating conversations. **(@Nicholas)**

---

## 🚩 Milestone 2: Video Artifacts

### 📖 User Story: Locate Video File
> "As a forensic investigator, I want to locate the 'meme' video file on the hard drive so that I can analyze it for evidence of creation and distribution."

#### Issue: Carve for Video File
- [ ] **Run File Carving**: Run Scalpel on the disk image's unallocated space. **(@Luis)**
- [ ] **Configure Signatures**: Configure tool to search for video headers/footers. **(@Luis)**
- [ ] **Review Carved Files**: Review files to identify the "meme" video. **(@Seth)**

#### Issue: Search for Video File by Hash
- [ ] **Obtain Hash**: Obtain the cryptographic hash (e.g., SHA-256) of the "meme" video. **(@Luis)**
- [ ] **Run Hash Search**: Run a hash-based search to locate the file on the disk image. **(@Luis)**

### 📖 User Story: Video Metadata
> "As a forensic investigator, I want to examine the metadata of the 'meme' video so that I can determine its creation date and origin."

#### Issue: Extract Video Metadata
- [ ] **Run ExifTool**: Run ExifTool against the recovered video. **(@Luis)**
- [ ] **Export Metadata**: Export output to a text file. **(@Nicholas)**
- [ ] **Examine Timestamps**: Examine creation, modification, and access timestamps. **(@Seth)**

#### Issue: Correlate Video Timestamps
- [ ] **Update Master Timeline**: Add video timestamps to the master timeline spreadsheet. **(@Nicholas)**
- [ ] **Correlate User Activity**: Look for activity occurring just before video creation. **(@Seth)**

### 📖 User Story: Video Editing Software Evidence
> "As a forensic investigator, I want to find evidence of video editing software in prefetch files and program history."

#### Issue: Analyze Prefetch Files
- [ ] **Navigate to Prefetch**: Navigate to `C:\Windows\Prefetch`. **(@Luis)**
- [ ] **Parse Prefetch Files**: Use a parser to examine `.pf` files. **(@Luis)**
- [ ] **Search Editing Apps**: Search for video editing apps, execution counts, and run times. **(@Seth)**

#### Issue: Examine UserAssist Registry Key


[Image of Windows Registry structure]

- [ ] **Mount Registry Hive**: Mount the `NTUSER.DAT` hive. **(@Luis)**
- [ ] **Navigate to UserAssist**: Navigate to the UserAssist key. **(@Luis)**
- [ ] **Decode Key Data**: Use a tool to decode obfuscated ROT-13 key data. **(@Luis)**
- [ ] **Document Programs**: Document video editing programs, run counts, and last execution. **(@Nicholas)**

---

## 🚩 Milestone 3: Browser History & Downloads

### 📖 User Story: Browser History Analysis
> "As a forensic investigator, I want to analyze John Smith's browser history so that I can identify visits to websites used for sharing the video."

#### Issue: Recover Browser History
- [ ] **Navigate to Browser Data**: Go to data directory for Chrome/Firefox/Edge. **(@Luis)**
- [ ] **Parse History**: Use a forensic browser history parser. **(@Luis)**

#### Issue: Filter History for Relevant Sites
- [ ] **Review Social Media**: Check for visits to social media or file-upload sites. **(@Seth)**
- [ ] **Screenshot URLs**: Screenshot relevant URL visits with timestamps. **(@Nicholas)**

### 📖 User Story: Download Artifacts
> "As a forensic investigator, I want to examine download artifacts for evidence of the video being downloaded or uploaded."

#### Issue: Analyze Download History
- [ ] **Parse Download History**: Use forensic tool to parse download history. **(@Luis)**
- [ ] **Search for Video**: Search entries related to the "meme" video. **(@Seth)**

#### Issue: Investigate Browser Cache
- [ ] **Analyze Cache for Video**: Analyze cache for remnants of the video file. **(@Luis)**
- [ ] **Look for Upload Pages**: Look for cached pages related to uploads/streaming. **(@Seth)**

---

## 🚩 Milestone 4: USB Device History

### 📖 User Story: USB Registry Analysis
> "As a forensic investigator, I want to analyze the Windows Registry for USB device history to determine if the video was transferred to an external drive."

#### Issue: Extract and Analyze SYSTEM Registry Hive
- [ ] **Extract SYSTEM Hive**: Extract from disk image. **(@Luis)**
- [ ] **Open Hive**: Use registry viewer. **(@Luis)**
- [ ] **Document USB Devices**: Navigate to `SYSTEM\CurrentControlSet\Enum\USBSTOR` and document vendor/product/serial. **(@Luis)**

#### Issue: Extract and Analyze NTUSER.DAT Registry Hive
- [ ] **Extract NTUSER.DAT**: Extract for John Smith's account. **(@Luis)**
- [ ] **Identify Volume GUIDs**: Navigate to `MountedDevices` key to find volume GUIDs. **(@Luis)**
- [ ] **Correlate Devices**: Link USBSTOR entries with MountedDevices entries. **(@Luis)**

---

## 🚩 Milestone 5: Overall Case Management

### 📖 User Story: Timeline Creation
> "As a forensic investigator, I want to create a detailed forensic timeline so that I can correlate all recovered artifacts."

#### Issue: Aggregate All Timestamps
- [ ] **Create Spreadsheet**: Columns: Timestamp, Artifact Type, Source, Description. **(@Nicholas)**
- [ ] **Enter Data**: Manually enter data from previous steps. **(@Nicholas)**

#### Issue: Build a Narrative Timeline
- [ ] **Sort Data**: Sort spreadsheet chronologically. **(@Nicholas)**
- [ ] **Write Narrative**: Connect events to allegations. **(@Seth)**

### 📖 User Story: Final Report
> "As a forensic investigator, I want to produce a final forensic report."

#### Issue: Draft the Findings and Conclusions
- [ ] **Draft Findings**: Describe evidence found (non-technical). **(@Seth)**
- [ ] **Draft Conclusion**: State if evidence supports/disproves allegations. **(@Seth)**

#### Issue: Prepare Final Report with Appendices
- [ ] **Add TOC**: Add table of contents and page numbers. **(@Nicholas)**
- [ ] **Add Appendices**: Add screenshots and timeline. **(@Nicholas)**
- [ ] **Spell Check**: Final spell and grammar check. **(@Nicholas)**
- [ ] **Save PDF**: Save final report. **(@Nicholas)**