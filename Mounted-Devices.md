## 📂 Registry Key: MountedDevices
**Hive:** `NTUSER.DAT` (or SYSTEM depending on OS version mapping)
**Key:** `\SYSTEM\MountedDevices`

### 🔗 Device Mapping Table

| Drive Letter | Volume GUID | Linked USB Serial Number |
| :--- | :--- | :--- |
| **C:** | `\??\Volume{guid-1}` | (Internal Hard Drive) |
| **D:** | `\??\Volume{guid-2}` | (Internal Recovery) |
| **E:** | `\??\Volume{guid-3}` | `4C53000...` (SanDisk Cruzer) |

**Conclusion:** The user "John Smith" successfully mounted the SanDisk Cruzer as the **E:** drive.