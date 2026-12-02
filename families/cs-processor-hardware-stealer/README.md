# CSProcessorHardwareStealer

## Overview / Tổng quan

### English

CSProcessorHardwareStealer is a CyStack-coined identifier for
an ultra-minimal `information.txt` device dossier observed in
multi-builder Telegram reseller packs. The body is a flat
four-field `Key: Value` header followed by two tight-bracket
sections. The header carries `User Name:`, `Display Resolution:`, `Local Time:` (a European dot-date
`DD.MM.YYYY HH:MM:SS`) and `Antivirus:`. A `[Hardware]`
section then lists `Processor:` (the CPU product-name string),
`Cores:`, `Threads:` and `RAM:`, and a `[Software]` section
lists installed application names one per line with no
indentation.

The dossier carries no network block (no public or local IP,
no country or city), no machine-identity preamble (no machine
identifier, globally-unique identifier, or hardware id), no
install-path or file-hash pair, and no operating-system line,
so the network, identity and operating-system slots stay
empty. The reseller handle appears only in the victim-folder
path, not in the body, and the same minimal shape is observed
under more than one reseller.

Family attribution is provisional pending a published
threat-intel mapping. No surveyed curated vendor or community
catalogue documents a family emitting this minimal header
over a `Processor:`-bearing `[Hardware]` / `[Software]`
bracket-section pair, and the layout carries no banner,
self-label or channel string to anchor an attribution on. The
closest cataloged sibling layouts emit a `[Hardware]` section
with only core, thread and memory counts and no CPU
product-name line, and additionally require either an
operating-system line or an install-path and file-hash pair
this body omits, so they are tracked under their own
profiles.

### Tiếng Việt

CSProcessorHardwareStealer là một định danh do CyStack đặt tên cho một hồ sơ thiết bị `information.txt` tối giản được quan sát trong các bộ công cụ reseller đa trình tạo (multi-builder) trên Telegram. Phần nội dung là một tiêu đề `Key: Value` gồm bốn trường dạng dẹt (flat), theo sau là hai mục có dấu ngoặc sát nhau. Tiêu đề mang theo `User Name:`, `Display Resolution:`, `Local Time:` (một định dạng ngày kiểu châu Âu dùng dấu chấm `DD.MM.YYYY HH:MM:SS`) và `Antivirus:`. Tiếp đó, mục `[Hardware]` liệt kê `Processor:` (chuỗi tên sản phẩm CPU), `Cores:`, `Threads:` và `RAM:`, còn mục `[Software]` liệt kê tên các ứng dụng đã cài đặt, mỗi tên một dòng, không có thụt đầu dòng.

Hồ sơ này không mang theo khối thông tin mạng (không có IP công khai hay IP nội bộ, không có quốc gia hay thành phố), không có phần mở đầu định danh máy (không có mã định danh máy, mã định danh duy nhất toàn cục, hay mã định danh phần cứng), không có đường dẫn cài đặt hoặc cặp mã băm tệp, và không có dòng hệ điều hành, do đó các vị trí dành cho thông tin mạng, định danh và hệ điều hành đều để trống. Tên định danh reseller chỉ xuất hiện trong đường dẫn thư mục nạn nhân, không nằm trong phần nội dung, và cùng một cấu trúc dữ liệu tối giản này được quan sát ở nhiều reseller khác nhau.

Việc quy kết họ mã độc chỉ mang tính tạm thời, chờ có bản đồ tình báo mối đe dọa đã được công bố. Không có danh mục nhà cung cấp hay cộng đồng được khảo sát nào ghi nhận một họ mã độc tạo dữ liệu đầu ra với tiêu đề tối giản này cùng cặp mục ngoặc `[Hardware]` / `[Software]` mang `Processor:`, và cấu trúc dữ liệu này không có banner, nhãn tự xưng hay chuỗi kênh nào để làm căn cứ quy kết. Các cấu trúc dữ liệu liên quan gần nhất đã được phân loại tạo dữ liệu đầu ra cho một mục `[Hardware]` chỉ chứa số lượng core, thread và dung lượng bộ nhớ, không có dòng tên sản phẩm CPU, và còn yêu cầu thêm hoặc dòng hệ điều hành hoặc cặp đường dẫn cài đặt và mã băm tệp mà phần nội dung này không có, nên chúng được theo dõi dưới các hồ sơ riêng của mình.

## Research status / Trạng thái nghiên cứu

- Classification / Phân loại: **CyStack tracking name / Tên theo dõi do CyStack đặt**
- Attribution confidence: **unknown**
- Aliases: `Minimal Processor/Hardware information panel`
- Variants observed: **1**
- CyStack observations represented: **1**

## What it targets / Mục tiêu thường gặp

| English | Tiếng Việt |
|---|---|
| Browser saved credentials and cookies | Thông tin xác thực và cookie được lưu trong trình duyệt |
| Crypto wallet extensions and desktop clients | Tiện ích mở rộng và ứng dụng desktop ví crypto |
| System hardware and installed-software inventory | Thông tin phần cứng hệ thống và danh sách phần mềm đã cài đặt |

## Detection notes / Ghi chú nhận diện

### English

Requires ten line-anchored markers at column 0: `User Name:`,
`Display Resolution:`, `Local Time:`, `Antivirus:`,
`[Hardware]`, `[Software]`, `Processor:`, `Cores:`,
`Threads:` and `RAM:`. The `Processor:` line inside the
`[Hardware]` section is the positive discriminator against the
sibling bracket-section panels, whose hardware sections carry
only core, thread and memory counts. Bodies that also carry an
operating-system line, or an install-path plus file-hash pair
with a machine-identity preamble, are a sibling layout and are
excluded so this minimal form never overlaps them.

### Tiếng Việt

Yêu cầu mười dấu hiệu neo theo dòng tại cột 0: `User Name:`, `Display Resolution:`, `Local Time:`, `Antivirus:`, `[Hardware]`, `[Software]`, `Processor:`, `Cores:`, `Threads:` và `RAM:`. Dòng `Processor:` trong mục `[Hardware]` là yếu tố phân biệt tích cực so với các bảng có mục ngoặc liên quan, vì các mục phần cứng của chúng chỉ chứa số lượng core, thread và dung lượng bộ nhớ. Các phần nội dung có thêm dòng hệ điều hành, hoặc có cặp đường dẫn cài đặt kèm mã băm tệp cùng phần mở đầu định danh máy, là cấu trúc dữ liệu liên quan khác và bị loại trừ để dạng tối giản này không bao giờ trùng lặp với chúng.

## Observed log variants

### `v_d341a66c9bc205a0fa9c344c9df30114`

- Format ID: `cs-processor-hardware-stealer`
- Observed filenames: `information.txt`
- Panel brand: -
- Distribution channel: -
- Attribution confidence: **unknown**
- Historical records represented: **1**
- Representative sample: [open sample](samples/v_d341a66c9bc205a0fa9c344c9df30114/information.txt)
- Sample SHA-256: `78ef216a368d8d5b57f96cd6c07e2b836270309a6dc39d0c993bd4dc04e533e6`
- Sample provenance: CyStack Threat Intelligence collection, scrubbed for public research

Recognition anchors:

- Stable markers: `[Hardware]`, `[Software]`
- Field labels: `Antivirus`, `Cores`, `Display Resolution`, `Local Time`, `Processor`, `RAM`, `Threads`, `User Name`, `VideoCard`


## MITRE ATT&CK

| Technique | English | Tiếng Việt |
|---|---|---|
| [T1555](https://attack.mitre.org/techniques/T1555/) | Credentials from Password Stores | Thông tin xác thực từ kho mật khẩu |
| [T1555.003](https://attack.mitre.org/techniques/T1555/003/) | Credentials from Web Browsers | Thông tin xác thực từ trình duyệt web |
| [T1539](https://attack.mitre.org/techniques/T1539/) | Steal Web Session Cookie | Đánh cắp cookie phiên web |
| [T1005](https://attack.mitre.org/techniques/T1005/) | Data from Local System | Dữ liệu từ hệ thống cục bộ |
| [T1082](https://attack.mitre.org/techniques/T1082/) | System Information Discovery | Dò tìm thông tin hệ thống |
| [T1518](https://attack.mitre.org/techniques/T1518/) | Software Discovery | Dò tìm phần mềm |

## Related catalog profiles

- None recorded.

## Sources

- CyStack-observed log structure; no external family source recorded.

Machine-readable record: [family.json](family.json)
