# CSSectionedSysInfoStealer

## Overview / Tổng quan

### English

CSSectionedSysInfoStealer is a CyStack-coined identifier for
a `system_info.txt` shape observed under Telegram reseller
cloud distributions. The body opens with a decorated
`========== SYSTEM INFORMATION ==========` title line and
splits the victim inventory into single-word bracketed
sections — `[Operating System]`, `[User]`, `[CPU]`,
`[Memory]`, `[Graphics]`, `[Storage]` — each carrying its
own `Key: Value` fields. The `[Operating System]` section
ships a bare `Windows:` OS string plus `Architecture:` and
`HWID:`; `[User]` ships `Username:` and `IP:`; `[CPU]` ships
`Processor:` with a `Physical Cores:` / `Logical Processors:`
core-count pair; `[Memory]` ships `Total RAM:` /
`Available RAM:` / `Used RAM:`; `[Graphics]` nests one or
more `GPU N:` sub-blocks with `Name:` / `Video Memory:`; and
`[Storage]` nests `Disk N:` sub-blocks with `Model:` /
`Interface:` / `Capacity:`. The file closes with a
build-config flag footer of `api:` / `browsers:` / `proc:` /
`pipe:` / `screen:` true/false module toggles.

The reseller handle appears only in the victim-folder path
(for example `[<CC>]by[@LuciferTraffic][<id>]/ system_info.txt` inside a `<count>_PCs[@LuciferTraffic]`
pack) and is a redistribution label, not a family name. The
same builder is also re-uploaded by the Russia 34 reseller,
which stamps a `russia34.eth` / `russia34.com` channel
literal or a `Version: Russia 34` / `Computer Name: Russia 34` self-watermark; those watermarked bodies are
tracked under a separate reseller profile and are excluded
from this one.

Family attribution is provisional pending a published
threat-intel mapping. No surveyed CTI source documents the
sectioned `SYSTEM INFORMATION` layout together with the
`api/browsers/proc/pipe/screen` config-flag footer, so the
family name preserves the structural shape rather than
asserting a known family.

### Tiếng Việt

CSSectionedSysInfoStealer là một định danh do CyStack đặt cho một cấu trúc dữ liệu `system_info.txt` được quan sát trong các bản phân phối trên cloud của các reseller trên Telegram. Phần nội dung mở đầu bằng một dòng tiêu đề được trang trí `========== SYSTEM INFORMATION ==========` và chia danh sách thông tin nạn nhân thành các mục một từ đặt trong dấu ngoặc vuông — `[Operating System]`, `[User]`, `[CPU]`, `[Memory]`, `[Graphics]`, `[Storage]` — mỗi mục mang các trường `Key: Value` riêng của nó. Mục `[Operating System]` chứa một chuỗi hệ điều hành `Windows:` trơn cùng với `Architecture:` và `HWID:`; `[User]` chứa `Username:` và `IP:`; `[CPU]` chứa `Processor:` cùng với một cặp số lõi `Physical Cores:` / `Logical Processors:`; `[Memory]` chứa `Total RAM:` / `Available RAM:` / `Used RAM:`; `[Graphics]` lồng một hoặc nhiều khối con `GPU N:` với `Name:` / `Video Memory:`; và `[Storage]` lồng các khối con `Disk N:` với `Model:` / `Interface:` / `Capacity:`. Tệp kết thúc bằng phần chân trang gồm các cờ cấu hình build `api:` / `browsers:` / `proc:` / `pipe:` / `screen:` dạng bật/tắt mô-đun true/false.

Tên của reseller chỉ xuất hiện trong đường dẫn thư mục nạn nhân (ví dụ `[<CC>]by[@LuciferTraffic][<id>]/ system_info.txt` bên trong gói `<count>_PCs[@LuciferTraffic]`) và đây là nhãn tái phân phối, không phải tên họ mã độc. Cùng một builder này cũng được reseller Russia 34 tải lên lại, đóng dấu một chuỗi kênh `russia34.eth` / `russia34.com` hoặc một dấu watermark riêng `Version: Russia 34` / `Computer Name: Russia 34`; những bản có watermark này được theo dõi dưới một hồ sơ reseller riêng và bị loại trừ khỏi hồ sơ này.

Việc quy kết họ mã độc chỉ là tạm thời, chờ một ánh xạ CTI đã công bố. Không có nguồn CTI nào được khảo sát ghi nhận cấu trúc `SYSTEM INFORMATION` được phân chia theo mục cùng với phần chân trang cờ cấu hình `api/browsers/proc/pipe/screen`, do đó tên họ mã độc này được đặt theo cấu trúc dữ liệu quan sát được, chứ không phải khẳng định đây là một họ mã độc đã biết.

## Research status / Trạng thái nghiên cứu

- Classification / Phân loại: **CyStack tracking name / Tên theo dõi do CyStack đặt**
- Attribution confidence: **unknown**
- Aliases: `@LuciferTraffic sectioned SYSTEM INFORMATION`
- Variants observed: **1**
- CyStack observations represented: **1**

## What it targets / Mục tiêu thường gặp

| English | Tiếng Việt |
|---|---|
| Browser saved credentials and cookies | Thông tin xác thực và cookie đã lưu trong trình duyệt |
| Crypto wallet extensions and desktop clients | Tiện ích mở rộng và ứng dụng desktop của ví tiền mã hóa |
| System hardware and locale inventory | Thông tin phần cứng hệ thống và ngôn ngữ/vùng miền |

## Detection notes / Ghi chú nhận diện

### English

Requires three line-anchored anchors together: the decorated
`========== SYSTEM INFORMATION ==========` title literal, the
`[Operating System]` bracketed section marker, and the
`Physical Cores:` / `Logical Processors:` CPU key pair. The
core-count pair does not appear in any other registered
format, and the decorated title literal excludes the
`SYSTEM INFORMATION REPORT` .NET-shape bodies (which use
bracketed-with-spaces section markers such as `[ OS ]` /
`[ HARDWARE ]` and never emit `[Operating System]`). Bodies
carrying a `russia34.eth` / `russia34.com` channel literal or
a `Version: Russia 34` / `Computer Name: Russia 34`
self-watermark are the Russia 34 reseller re-up of the same
builder and are excluded so the two profiles never
double-claim.

### Tiếng Việt

Cần có đồng thời ba mốc nhận diện gắn theo dòng: chuỗi tiêu đề được trang trí `========== SYSTEM INFORMATION ==========`, dấu hiệu mục đặt trong dấu ngoặc vuông `[Operating System]`, và cặp khóa CPU `Physical Cores:` / `Logical Processors:`. Cặp số lõi này không xuất hiện trong bất kỳ định dạng nào khác đã được ghi nhận, và chuỗi tiêu đề được trang trí này loại trừ các bản có cấu trúc dữ liệu .NET `SYSTEM INFORMATION REPORT` (vốn sử dụng dấu hiệu mục đặt trong dấu ngoặc vuông có khoảng trắng như `[ OS ]` / `[ HARDWARE ]` và không bao giờ tạo dữ liệu đầu ra `[Operating System]`). Các bản mang chuỗi kênh `russia34.eth` / `russia34.com` hoặc dấu watermark riêng `Version: Russia 34` / `Computer Name: Russia 34` là bản tải lên lại của cùng builder này bởi reseller Russia 34 và bị loại trừ để hai hồ sơ không trùng lặp quy kết lẫn nhau.

## Observed log variants

### `v_7e595be8e6f3eab9464b8f11ab70cb3c`

- Format ID: `cs-sectioned-sysinfo-stealer`
- Observed filenames: `system_info.txt`
- Panel brand: `bracketed-section SYSTEM INFORMATION + api/browsers/proc/pipe/screen footer`
- Distribution channel: -
- Attribution confidence: **unknown**
- Historical records represented: **1**
- Representative sample: [open sample](samples/v_7e595be8e6f3eab9464b8f11ab70cb3c/system_info.txt)
- Sample SHA-256: `cf46eddf63b2d669ffd69b5be178ba0c393ffbfcec7e7d20425bd3c7a33971a1`
- Sample provenance: CyStack Threat Intelligence collection, scrubbed for public research

Recognition anchors:

- Stable markers: `========== SYSTEM INFORMATION ==========`, `[CPU]`, `[Graphics]`, `[Memory]`, `[Operating System]`, `[Storage]`, `[User]`
- Field labels: `api`, `Architecture`, `Available RAM`, `browsers`, `Capacity`, `Disk 1`, `GPU 1`, `HWID`, `Interface`, `IP`, `Logical Processors`, `Model`, `Name`, `Physical Cores`, `pipe`, `proc`, `Processor`, `screen`, `Total RAM`, `Used RAM`, `Username`, `Video Memory`, `Windows`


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
