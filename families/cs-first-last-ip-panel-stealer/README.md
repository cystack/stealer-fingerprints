# CSFirstLastIpPanelStealer

## Overview / Tổng quan

### English

CSFirstLastIpPanelStealer is a CyStack-coined identifier for a
`info.txt` system profile recovered from a stealer web-panel
victim-detail page. The capture preserves the panel chrome - a
`SysInfo` tab header, a close glyph, and `Refresh` / `show less` controls - alongside the download-tab captions `Save Cookie ZIP`, `Password list <N>`, and `Cookie list`, with the
interior whitespace stripped from the field block.

The field vocabulary overlaps the Redline-panel lineage
(`BuildID`, `FileLocation`, `Username`, `HWID`, `ScreenSize`,
`TimeZone`, `UAC`, `Logdate`, `AvailableKeyboardLayouts`,
`Hardwares:`), but the panel adds a distinctive `FirstIP` /
`LastIP` first-seen and last-seen session pair, a second
`HWID2` hardware identifier, a `VersionWindowsDefender` /
`InstalledAV`
antivirus pair, an `Activecodepage` locale field, and a
verbatim `systeminfo` command dump (`HostName`, `OSName`,
`OSVersion`, hotfix and network-adapter enumerations,
virtualization-based-security status). Redline's own panel
tracks a single last-activity IP and a single HWID, so the
dual-identifier, first/last-IP composite is not canonical
Redline.

Attribution is provisional. No surveyed threat-intelligence
source documents this exact composite - the first/last-IP
session pair, the dual `HWID` / `HWID2` identifiers, and the
embedded `systeminfo` dump together - under a named family, so
the identifier preserves the observed panel-export shape
rather than asserting a known family on field-name overlap
alone.

### Tiếng Việt

CSFirstLastIpPanelStealer là định danh do CyStack đặt cho một hồ sơ hệ thống `info.txt` được thu thập từ trang chi tiết nạn nhân trên web panel của một mã độc đánh cắp thông tin. Bản ghi giữ nguyên giao diện panel - tiêu đề tab `SysInfo`, một ký hiệu đóng, cùng các điều khiển `Refresh` / `show less` - bên cạnh các chú thích tab tải xuống `Save Cookie ZIP`, `Password list <N>` và `Cookie list`, với khoảng trắng bên trong khối trường đã bị loại bỏ.

Tập hợp tên trường trùng lặp với dòng panel Redline (`BuildID`, `FileLocation`, `Username`, `HWID`, `ScreenSize`, `TimeZone`, `UAC`, `Logdate`, `AvailableKeyboardLayouts`, `Hardwares:`), nhưng panel này bổ sung một cặp phiên lần-đầu-thấy/lần-cuối-thấy `FirstIP` / `LastIP` đặc trưng, một định danh phần cứng `HWID2` thứ hai, một cặp phần mềm diệt virus `VersionWindowsDefender` / `InstalledAV`, một trường ngôn ngữ `Activecodepage`, và một bản kết xuất lệnh `systeminfo` nguyên văn (`HostName`, `OSName`, `OSVersion`, liệt kê bản vá nóng và bộ điều hợp mạng, trạng thái virtualization-based security). Panel riêng của Redline chỉ theo dõi một IP hoạt động cuối duy nhất và một HWID duy nhất, do đó cấu trúc dữ liệu kết hợp hai định danh cùng cặp IP đầu/cuối này không phải là Redline nguyên bản.

Việc quy kết chỉ mang tính tạm thời. Không có nguồn tình báo mối đe dọa nào được khảo sát ghi nhận chính xác tổ hợp này - cặp phiên IP đầu/cuối, cặp định danh kép `HWID` / `HWID2`, và bản kết xuất `systeminfo` được nhúng kèm theo - dưới tên của một họ mã độc cụ thể, vì vậy định danh này chỉ phản ánh đúng cấu trúc dữ liệu panel-export đã quan sát được, chứ không khẳng định đây là một họ mã độc đã biết chỉ dựa trên sự trùng lặp tên trường.

## Research status / Trạng thái nghiên cứu

- Classification / Phân loại: **CyStack tracking name / Tên theo dõi do CyStack đặt**
- Attribution confidence: **unknown**
- Aliases: `SysInfo FirstIP/LastIP panel export`
- Variants observed: **1**
- CyStack observations represented: **1**

## What it targets / Mục tiêu thường gặp

| English | Tiếng Việt |
|---|---|
| Browser saved credentials and cookies | Thông tin xác thực và cookie đã lưu trong trình duyệt |
| System hardware and locale inventory | Thông tin kiểm kê phần cứng và ngôn ngữ hệ thống |

## Detection notes / Ghi chú nhận diện

### English

Requires four substrings together: `FirstIP:` and `LastIP:`
(the first-seen and last-seen session pair, unique to this
panel across cataloged formats), `HWID2:` (a numbered second
hardware identifier emitted by no other cataloged body), and
`BuildID:` (the Redline-vocabulary build identifier). The key
tokens carry no interior whitespace, so the fingerprint holds
whether or not the panel export strips spaces from the field
block.

### Tiếng Việt

Yêu cầu bốn chuỗi con cùng xuất hiện: `FirstIP:` và `LastIP:` (cặp phiên lần-đầu-thấy và lần-cuối-thấy, chỉ xuất hiện riêng ở panel này trong số các định dạng đã được lập danh mục), `HWID2:` (một định danh phần cứng thứ hai được đánh số mà không có hệ thống nào khác đã được lập danh mục tạo dữ liệu đầu ra tương tự), và `BuildID:` (định danh bản build thuộc tập hợp tên trường của Redline). Các token chính không chứa khoảng trắng bên trong, do đó dấu hiệu nhận diện vẫn đứng vững bất kể panel-export có loại bỏ khoảng trắng khỏi khối trường hay không.

## Observed log variants

### `v_cb6e36417dc33e3dec22d1475b5dc05a`

- Format ID: `cs-first-last-ip-panel-stealer`
- Observed filenames: `info.txt`
- Panel brand: `SysInfo web-panel export (FirstIP/LastIP + HWID/HWID2; Save Cookie ZIP / Password list / Cookie list)`
- Distribution channel: -
- Attribution confidence: **unknown**
- Historical records represented: **1**
- Representative sample: [open sample](samples/v_cb6e36417dc33e3dec22d1475b5dc05a/info.txt)
- Sample SHA-256: `60cf6ae06d3f73d6a39ee6e496d0712ddd8905a2ca544f68d819b6f74b4a419f`
- Sample provenance: CyStack Threat Intelligence collection, scrubbed for public research

Recognition anchors:

- Stable markers: -
- Field labels: `01`, `02`, `03`, `04`, `05`, `06`, `Activecodepage`, `AppControlforBusinesspolicy`, `AppControlforBusinessusermodepolicy`, `AvailableKeyboardLayouts`, `AvailablePhysicalMemory`, `AvailableSecurityProperties`, `BIOSVersion`, `BuildID`, `ConnectionName`, `CPU`, `DHCPEnabled`, `DHCPServer`, `Domain`, `FileLocation`, `FirstIP`, `GPU`, `Hardwares`, `HostName`, `Hotfix(s`, `HWID`, `HWID2`, `Hyper-VRequirements`, `InputLocale`, `InstalledAV`, `LastIP`, `Logdate`, `LogonServer`, `NetworkCard(s`, `OriginalInstallDate`, `OSBuildType`, `OSConfiguration`, `OSManufacturer`, `OSName`, `OSVersion`, `PageFileLocation(s`, `Processor(s`, `ProductID`, `RegisteredOrganization`, `RegisteredOwner`, `RequiredSecurityProperties`, `ScreenSize`, `SecurityFeaturesEnabled`, `ServicesConfigured`, `ServicesRunning`, `Status`, `SystemBootTime`, `SystemDirectory`, `SystemLocale`, `SystemManufacturer`, `SystemModel`, `SystemType`, `TimeZone`, `TotalPhysicalMemory`, `UAC`, `Username`, `VersionWindowsDefender`, `Virtualization-basedsecurity`, `VirtualMemory`, `WindowsDirectory`


## MITRE ATT&CK

| Technique | English | Tiếng Việt |
|---|---|---|
| [T1555](https://attack.mitre.org/techniques/T1555/) | Credentials from Password Stores | Thông tin xác thực từ kho mật khẩu |
| [T1555.003](https://attack.mitre.org/techniques/T1555/003/) | Credentials from Web Browsers | Thông tin xác thực từ trình duyệt web |
| [T1539](https://attack.mitre.org/techniques/T1539/) | Steal Web Session Cookie | Đánh cắp cookie phiên web |
| [T1005](https://attack.mitre.org/techniques/T1005/) | Data from Local System | Dữ liệu từ hệ thống cục bộ |
| [T1082](https://attack.mitre.org/techniques/T1082/) | System Information Discovery | Dò tìm thông tin hệ thống |

## Related catalog profiles

- None recorded.

## Sources

- CyStack-observed log structure; no external family source recorded.

Machine-readable record: [family.json](family.json)
