# CSBareTimeSaveLogStealer

## Overview / Tổng quan

### English

CSBareTimeSaveLogStealer is a CyStack-coined identifier for
the unmarked base form of a dash-bullet `System.txt` builder
lineage observed in multi-builder Telegram reseller packs.
The body is a flat identity and hardware block in which every
field starts with a `-` prefix at column 0, with no section
headers and no operator build-marker line. The 15 fields are
`- System Installed:` (ISO date), `- Local Date:` (European
dot-date), `- Time Zone:`, `- Computer:`, `- User:`,
`- Language:`, `- Anti Virus:` (space between the two words),
a short numeric `- HWID:`, `- RAM Size:` with a spaced unit,
a two-key `- CPU Threads:` / `- CPU Cores:` split with no CPU
product-name field, an optional `- GPU:`, `- Display resolution:`, `- IP Address:`, `- Time Save Log:` (ISO save
timestamp) and `- Country:`. There is no operating-system
field, so the OS slot stays empty.

Other variants of the same dash-bullet lineage prepend a
distinctive operator build-marker line — an `- OS Version:`
identity line, an `- Azure Build:` build stamp, a
`- Redhive Stealer:` self-brand, or a `- Mops Stealer V<N>:`
plus `- Lid:` reseller preamble — and are tracked under their
own profiles. This bare form carries none of those marker
lines; the reseller handle appears only in the victim-folder
path and the bare shape is observed under more than one
reseller.

Family attribution is provisional pending a published
threat-intel mapping. No surveyed curated vendor or community
catalogue documents a family emitting this bare dash-bullet
`- Time Save Log:` plus two-key CPU-split vocabulary. The
two-key CPU split (cores and threads only, no product name
and no vendor line) is not the canonical Lumma four-key
split, so a Lumma attribution is not supported; canonical
Redline and Vidar vocabulary (`Operation System:` typo,
`MachineID` UUID, `AV:`) is also absent.

### Tiếng Việt

CSBareTimeSaveLogStealer là một định danh do CyStack đặt ra cho dạng cơ bản không có dấu hiệu đánh dấu (unmarked base form) thuộc dòng builder dấu gạch ngang-bullet `System.txt` được quan sát trong các gói bán lại (reseller pack) đa builder trên Telegram.
Phần nội dung là một khối thông tin định danh và phần cứng dạng phẳng, trong đó mỗi trường đều bắt đầu bằng tiền tố `-` tại cột 0, không có tiêu đề phần (section header) và không có dòng đánh dấu bản dựng (build-marker) của đối tượng vận hành. 15 trường bao gồm: `- System Installed:` (ngày theo chuẩn ISO), `- Local Date:` (ngày kiểu châu Âu dùng dấu chấm), `- Time Zone:`, `- Computer:`, `- User:`, `- Language:`, `- Anti Virus:` (có khoảng trắng giữa hai từ), một số `- HWID:` dạng số ngắn, `- RAM Size:` với đơn vị cách rời, một cấu trúc chia hai khóa `- CPU Threads:` / `- CPU Cores:` không có trường tên sản phẩm CPU, một `- GPU:` tùy chọn, `- Display resolution:`, `- IP Address:`, `- Time Save Log:` (mốc thời gian lưu theo chuẩn ISO) và `- Country:`. Không có trường hệ điều hành, nên ô dành cho OS luôn trống.

Các biến thể khác thuộc cùng dòng dấu gạch ngang-bullet này có thêm một dòng đánh dấu bản dựng đặc trưng của đối tượng vận hành ở phần đầu — một dòng định danh `- OS Version:`, một dấu bản dựng `- Azure Build:`, một tự thương hiệu `- Redhive Stealer:`, hoặc một đoạn mở đầu dành cho bên bán lại gồm `- Mops Stealer V<N>:` cộng `- Lid:` — và được theo dõi dưới các hồ sơ riêng của chúng. Dạng cơ bản (bare form) này không mang bất kỳ dòng đánh dấu nào trong số đó; tên bên bán lại (reseller handle) chỉ xuất hiện trong đường dẫn thư mục nạn nhân, và cấu trúc dữ liệu dạng cơ bản này được quan sát ở nhiều hơn một bên bán lại.

Việc quy kết họ mã độc vẫn chỉ mang tính tạm thời do chưa có bản đồ tình báo mối đe dọa (threat-intel mapping) nào được công bố. Không có danh mục nào của các hãng hoặc cộng đồng được khảo sát và chọn lọc mô tả một họ mã độc tạo dữ liệu đầu ra theo định dạng dấu gạch ngang-bullet dạng cơ bản này kết hợp với từ vựng `- Time Save Log:` và cấu trúc chia CPU hai khóa. Cấu trúc chia CPU hai khóa (chỉ gồm số nhân và số luồng, không có tên sản phẩm và không có dòng tên hãng) không phải là cấu trúc chia bốn khóa đặc trưng (canonical) của Lumma, nên quy kết cho Lumma không có cơ sở; từ vựng đặc trưng của Redline và Vidar (lỗi chính tả `Operation System:`, UUID `MachineID`, `AV:`) cũng không xuất hiện.

## Research status / Trạng thái nghiên cứu

- Classification / Phân loại: **CyStack tracking name / Tên theo dõi do CyStack đặt**
- Attribution confidence: **unknown**
- Aliases: `Bare dash-bullet Time Save Log panel`
- Variants observed: **1**
- CyStack observations represented: **1**

## What it targets / Mục tiêu thường gặp

| English | Tiếng Việt |
|---|---|
| Browser saved credentials and cookies | Thông tin xác thực và cookie được trình duyệt lưu lại |
| Crypto wallet extensions and desktop clients | Tiện ích mở rộng và ứng dụng desktop của ví tiền mã hóa |
| System hardware and locale inventory | Thông tin phần cứng hệ thống và vùng miền (locale) |

## Detection notes / Ghi chú nhận diện

### English

Requires six dash-bullet anchors line-anchored at column 0:
`- Time Save Log:`, `- Anti Virus:`, `- HWID:`,
`- Local Date:`, `- CPU Threads:`, `- CPU Cores:`. The
`- Time Save Log:` label is the lineage anchor and no other
cataloged format emits it. Bodies that also carry a
distinctive build-marker line — `- OS Version:`,
`- Azure Build:`, `- Redhive Stealer`, `- Mops Stealer V`,
`- Lid:`, `- Worker Tag:`, `- Configuration:` — or a
`Version: Russia 34` self-watermark are a marked variant and
are excluded so the bare form never overlaps a marked
sibling.

### Tiếng Việt

Yêu cầu sáu điểm neo (anchor) dạng dấu gạch ngang-bullet được neo tại cột 0: `- Time Save Log:`, `- Anti Virus:`, `- HWID:`, `- Local Date:`, `- CPU Threads:`, `- CPU Cores:`. Nhãn `- Time Save Log:` là điểm neo của cả dòng (lineage anchor) và không có định dạng nào khác trong danh mục tạo dữ liệu đầu ra với nhãn này. Các nội dung có kèm thêm một dòng đánh dấu bản dựng đặc trưng — `- OS Version:`, `- Azure Build:`, `- Redhive Stealer`, `- Mops Stealer V`, `- Lid:`, `- Worker Tag:`, `- Configuration:` — hoặc một dấu watermark tự thương hiệu `Version: Russia 34` được xem là biến thể có đánh dấu (marked variant) và bị loại trừ, nhằm đảm bảo dạng cơ bản (bare form) không bao giờ trùng lặp với các tệp/dấu vết liên quan có đánh dấu.

## Observed log variants

### `v_206dabffe65b050c0480ed67e982c438`

- Format ID: `cs-bare-time-save-log-stealer`
- Observed filenames: `System.txt`
- Panel brand: -
- Distribution channel: -
- Attribution confidence: **unknown**
- Historical records represented: **1**
- Representative sample: [open sample](samples/v_206dabffe65b050c0480ed67e982c438/System.txt)
- Sample SHA-256: `d765bf2fd8867e2c043ee4362427684efafed90bf4847da38b5a879f3ff04271`
- Sample provenance: CyStack Threat Intelligence collection, scrubbed for public research

Recognition anchors:

- Stable markers: -
- Field labels: `Anti Virus`, `Computer`, `Country`, `CPU Cores`, `CPU Threads`, `Display resolution`, `HWID`, `IP Address`, `Language`, `Local Date`, `RAM Size`, `System Installed`, `Time Save Log`, `Time Zone`, `User`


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
