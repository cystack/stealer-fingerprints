# CSArrowTagStealer

## Overview / Tổng quan

### English

CSArrowTagStealer is a CyStack-coined identifier for an
infostealer `System.txt` report written in a distinctive
arrow-delimited (`KEY-> value`) layout, observed redistributed
through the `@KhazanCloud` Telegram channel at
`[MIX]_<32-hex-id>_<YYYY-MM-DD-HH-MM>/System.txt` victim
folders. The report is wrapped in a dashed `Begin` / `End`
frame. A header block uses the `KEY-> value` arrow form for
the public IP, a 32-hex machine id, the two-letter country
code, an account / campaign id (`U<digits>`, echoed in a
trailing `COMMENTS->` line), an info-type tag, and a
self-identifying `Stealer: <build>` version string. A middle
`System Info:` section reverts to colon-delimited lines
(user, OS, computer name, locale, local time, ISP, screen
resolution, uptime, disks, browsers, running processes), and
a trailer repeats the arrow form for an MD5 and build / steal
/ upload timestamps.

The arrow-delimited header and the generic `Stealer:`
self-label are unattested across surveyed curated
threat-intelligence reporting and the community
stealer-format catalogues, which describe only
colon-delimited `System.txt` layouts. Breach-aggregator
listings index the `@KhazanCloud`
log dumps but describe the leaked data, not the malware, and
name no underlying builder. Attribution is therefore
unresolved: the `Stealer:` version tag is a generic
self-description, not a family claim. The stable
CSArrowTagStealer tracking name is retained so CyStack
intelligence references stay consistent; rename the profile
when public research identifies the underlying builder.

### Tiếng Việt

CSArrowTagStealer là tên định danh do CyStack đặt cho một dạng báo cáo `System.txt` của mã độc đánh cắp thông tin được viết theo bố cục phân tách bằng mũi tên (`KEY-> value`) đặc trưng, được ghi nhận lan truyền lại qua kênh Telegram `@KhazanCloud` tại các thư mục nạn nhân `[MIX]_<32-hex-id>_<YYYY-MM-DD-HH-MM>/System.txt`. Báo cáo được bọc trong một khung gạch ngang `Begin` / `End`. Một khối tiêu đề sử dụng dạng mũi tên `KEY-> value` cho địa chỉ IP công khai, mã định danh máy gồm 32 ký tự hex, mã quốc gia hai chữ cái, mã tài khoản/chiến dịch (`U<digits>`, được lặp lại ở dòng `COMMENTS->` phía sau), một thẻ loại thông tin, và chuỗi phiên bản tự nhận diện `Stealer: <build>`. Phần giữa `System Info:` quay lại dùng các dòng phân tách bằng dấu hai chấm (người dùng, hệ điều hành, tên máy tính, ngôn ngữ/vùng, giờ địa phương, ISP, độ phân giải màn hình, thời gian hoạt động, ổ đĩa, trình duyệt, tiến trình đang chạy), và phần cuối lặp lại dạng mũi tên cho giá trị MD5 cùng các mốc thời gian build/steal/upload.

Khối tiêu đề phân tách bằng mũi tên và nhãn tự mô tả `Stealer:` mang tính chung chung chưa từng được ghi nhận trong các báo cáo thông tin tình báo về mối đe dọa đã được tuyển chọn hay trong các danh mục bố cục mã độc đánh cắp thông tin của cộng đồng, vốn chỉ mô tả các bố cục `System.txt` phân tách bằng dấu hai chấm. Các danh sách tổng hợp dữ liệu rò rỉ có lập chỉ mục cho các bản dump log `@KhazanCloud` nhưng chỉ mô tả dữ liệu bị rò rỉ chứ không mô tả mã độc, và không nêu tên builder nền tảng. Do đó việc quy kết vẫn chưa được xác định: thẻ phiên bản `Stealer:` chỉ là một mô tả tự nhận diện mang tính chung chung, không phải là tuyên bố về họ mã độc. Tên theo dõi ổn định CSArrowTagStealer được giữ nguyên để các tham chiếu tình báo của CyStack luôn nhất quán; hãy đổi tên hồ sơ này khi nghiên cứu công khai xác định được builder nền tảng.

## Research status / Trạng thái nghiên cứu

- Classification / Phân loại: **CyStack tracking name / Tên theo dõi do CyStack đặt**
- Attribution confidence: **unknown**
- Aliases: `@KhazanCloud`, `arrow-tag System.txt panel`
- Variants observed: **1**
- CyStack observations represented: **1**

## What it targets / Mục tiêu thường gặp

| English | Tiếng Việt |
|---|---|
| Browser saved credentials and cookies | Thông tin xác thực và cookie đã lưu trong trình duyệt |
| System hardware, locale, and network fingerprint | Dấu vết nhận dạng phần cứng, ngôn ngữ/vùng và mạng của hệ thống |
| Public IP, machine id, and geolocation metadata | Địa chỉ IP công khai, mã định danh máy và dữ liệu vị trí địa lý |

## Detection notes / Ghi chú nhận diện

### English

The header block uses an arrow (`KEY-> value`) delimiter
rather than the colon form every documented `System.txt`
layout uses. The co-occurrence of the `IP->`, `ID->`,
`ACC->`, `INF->`, and `VER->` arrow-tags at line start is
the cleanest fingerprint; the `ACC-> U<digits>` account id,
the `INF-> System` info-type tag, and the `VER-> Stealer: <build>` self-label are the most distinctive markers. The
colon-delimited `System Info:` block in the middle carries
the per-victim hardware and locale fields.

### Tiếng Việt

Khối tiêu đề sử dụng ký tự phân tách mũi tên (`KEY-> value`) thay vì dạng dấu hai chấm mà mọi bố cục `System.txt` đã được ghi nhận sử dụng. Sự xuất hiện đồng thời của các thẻ mũi tên `IP->`, `ID->`, `ACC->`, `INF->` và `VER->` ở đầu dòng là dấu hiệu nhận diện rõ ràng nhất; mã tài khoản `ACC-> U<digits>`, thẻ loại thông tin `INF-> System` và nhãn tự mô tả `VER-> Stealer: <build>` là những dấu hiệu đặc trưng nhất. Khối `System Info:` phân tách bằng dấu hai chấm ở giữa chứa các trường phần cứng và ngôn ngữ/vùng theo từng nạn nhân.

## Observed log variants

### `v_b5b2780888193176aeb296469c2b40cd`

- Format ID: `cs-arrow-tag-stealer`
- Observed filenames: `System.txt`
- Panel brand: `VER-> Stealer:`
- Distribution channel: `@KhazanCloud`
- Attribution confidence: **unknown**
- Historical records represented: **1**
- Representative sample: [open sample](samples/v_b5b2780888193176aeb296469c2b40cd/System.txt)
- Sample SHA-256: `14b3f380b44d5744ecd901821665badbc9b22c27ac57b0210ac54469d3ad48c0`
- Sample provenance: CyStack Threat Intelligence collection, scrubbed for public research

Recognition anchors:

- Stable markers: `VER-> Stealer:`
- Field labels: `BiosTime`, `Browsers`, `Chrome`, `City`, `Computer`, `Country_long`, `Country_short`, `Desktop`, `Domain`, `Edge`, `HDDs`, `Input Locale`, `Installed names`, `Installed path`, `IsBattery`, `Isp`, `Language`, `LanguageEx`, `Local_Country`, `Logical processor count`, `MAC Address`, `Mute`, `Network Card [1`, `Network Card [2`, `Network Card [3`, `Network Card [4`, `Network Card [5`, `Network Card [6`, `Network Card [7`, `NUMA Node count`, `OS`, `OS Name`, `OS Version`, `PowerLevel`, `Printer`, `Processes`, `Processor Core count`, `Processor Name`, `Profile`, `Region`, `System Advanced Info`, `System Info`, `System Locale`, `System Manufacturer`, `System Model`, `System Type`, `SystemHiddenFiles`, `SYSTEMINFO`, `Time`, `Time Zone`, `TimezoneEx`, `Total Physical Memory`, `Tray`, `Uptime`, `User`, `Volume`, `Wallpaper`, `Wifi`, `Zipcode`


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

## Observed distribution channels

- <https://t.me/KhazanCloud>

## Sources

- CyStack-observed log structure; no external family source recorded.

Machine-readable record: [family.json](family.json)
