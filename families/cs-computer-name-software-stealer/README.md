# CSComputerNameSoftwareStealer

## Overview / Tổng quan

### English

CSComputerNameSoftwareStealer is a CyStack-coined identifier
for an ultra-minimal `information.txt` device dossier observed
in multi-builder Telegram reseller packs. The body is a flat
six-field `Key: Value` header followed by a single
`[Software]` installed-application section. The header carries
`Windows:` (the operating-system product and build string),
`Computer Name:` (the hostname), `User Name:`, `Display Resolution:`, `Local Time:` (a European dot-date
`DD.MM.YYYY HH:MM:SS`) and `Antivirus:`. Installed-application
names are listed one per line, indented beneath the
`[Software]` header.

The dossier carries no network block (no public or local IP,
no country or city — the reseller tag and victim address
appear only in the folder name), no machine-identity preamble
(no machine identifier, globally-unique identifier, or
hardware id), no install-path or file-hash pair, and no
hardware-inventory section (no processor, core, thread or
memory fields), so the network, identity and hardware slots
stay empty. The same minimal shape is observed under more than
one reseller.

Family attribution is provisional pending a published
threat-intel mapping. No surveyed curated vendor or community
catalogue documents a family emitting this operating-system
and hostname header over a software-only installed-application
section with no hardware inventory, and the layout carries no
banner, self-label or channel string to anchor an attribution
on. The closest cataloged sibling layouts reuse the same
four-field device header but ship a hardware-inventory section
this body omits entirely, so they are tracked under their own
profiles.

### Tiếng Việt

CSComputerNameSoftwareStealer là định danh do CyStack đặt cho một dạng hồ sơ thiết bị `information.txt` cực kỳ tối giản, được quan sát trong các bộ bán lại (reseller pack) đa builder trên Telegram. Phần thân là một tiêu đề `Key: Value` gồm sáu trường phẳng, theo sau là một phần duy nhất liệt kê ứng dụng đã cài đặt `[Software]`. Tiêu đề mang các trường `Windows:` (tên sản phẩm và chuỗi build của hệ điều hành), `Computer Name:` (tên máy), `User Name:`, `Display Resolution:`, `Local Time:` (ngày theo định dạng dấu chấm kiểu châu Âu `DD.MM.YYYY HH:MM:SS`) và `Antivirus:`. Tên các ứng dụng đã cài đặt được liệt kê mỗi tên một dòng, thụt lề dưới tiêu đề `[Software]`.

Hồ sơ này không mang khối mạng (không có IP công khai hoặc cục bộ, không có quốc gia hay thành phố — thẻ reseller và địa chỉ nạn nhân chỉ xuất hiện trong tên thư mục), không có phần mở đầu định danh máy (không có mã định danh máy, mã định danh duy nhất toàn cục, hay mã phần cứng), không có cặp đường dẫn cài đặt - mã băm tệp, và không có phần kiểm kê phần cứng (không có các trường bộ xử lý, nhân, luồng hay bộ nhớ), nên các vị trí dành cho thông tin mạng, định danh và phần cứng đều để trống. Cấu trúc tối giản tương tự này được quan sát ở nhiều hơn một đối tượng reseller.

Việc quy kết họ mã độc vẫn còn tạm thời, chờ một ánh xạ thông tin tình báo về mối đe dọa đã được công bố. Không có danh mục đã được khảo sát của bất kỳ nhà cung cấp hay cộng đồng uy tín nào ghi lại một họ mã độc tạo dữ liệu đầu ra là tiêu đề hệ điều hành và tên máy này cùng với một phần ứng dụng đã cài đặt chỉ liên quan đến phần mềm mà không có kiểm kê phần cứng, và cấu trúc dữ liệu này không mang banner, nhãn tự xưng hay chuỗi kênh nào để làm cơ sở quy kết. Các cấu trúc dữ liệu liên quan gần nhất đã được phân loại tái sử dụng cùng tiêu đề thiết bị bốn trường nhưng đi kèm một phần kiểm kê phần cứng mà thân dữ liệu này hoàn toàn bỏ qua, nên chúng được theo dõi dưới các hồ sơ riêng của chúng.

## Research status / Trạng thái nghiên cứu

- Classification / Phân loại: **CyStack tracking name / Tên theo dõi do CyStack đặt**
- Attribution confidence: **unknown**
- Aliases: `Computer Name and Software-only information panel`
- Variants observed: **1**
- CyStack observations represented: **1**

## What it targets / Mục tiêu thường gặp

| English | Tiếng Việt |
|---|---|
| Browser saved credentials and cookies | Thông tin xác thực và cookie đã lưu trên trình duyệt |
| Crypto wallet extensions and desktop clients | Tiện ích mở rộng và ứng dụng desktop của ví tiền điện tử |
| Installed-software inventory | Kiểm kê phần mềm đã cài đặt |

## Detection notes / Ghi chú nhận diện

### English

Requires seven line-anchored markers at column 0: `Windows:`,
`Computer Name:`, `User Name:`, `Display Resolution:`,
`Local Time:`, `Antivirus:` and `[Software]`. The
`Computer Name:` header line and the absence of any
hardware-inventory section are the discriminators against the
sibling bracket-section panels, which require a hardware
section and omit the hostname line. Bodies that also carry a
hardware-inventory section, or an install-path plus file-hash
pair with a machine-identity preamble, are a sibling layout
and are excluded so this software-only form never overlaps
them.

### Tiếng Việt

Yêu cầu bảy dấu hiệu nhận diện gắn theo dòng tại cột 0: `Windows:`, `Computer Name:`, `User Name:`, `Display Resolution:`, `Local Time:`, `Antivirus:` và `[Software]`. Dòng tiêu đề `Computer Name:` và việc không có bất kỳ phần kiểm kê phần cứng nào là các yếu tố phân biệt với các panel có cấu trúc dấu ngoặc liên quan, vốn yêu cầu phải có phần phần cứng và không có dòng tên máy. Các thân dữ liệu có thêm phần kiểm kê phần cứng, hoặc cặp đường dẫn cài đặt kèm mã băm tệp cùng với phần mở đầu định danh máy, là một cấu trúc dữ liệu liên quan khác và bị loại trừ để dạng chỉ-phần-mềm này không bao giờ trùng lặp với chúng.

## Observed log variants

### `v_508448e1f062fbc54e22a0f46cc23ea8`

- Format ID: `cs-computer-name-software-stealer`
- Observed filenames: `information.txt`
- Panel brand: -
- Distribution channel: -
- Attribution confidence: **unknown**
- Historical records represented: **1**
- Representative sample: [open sample](samples/v_508448e1f062fbc54e22a0f46cc23ea8/information.txt)
- Sample SHA-256: `1e2979445c026ef9ff20cde2bc5c0366608698b7ccac395efc006d55e124cdc4`
- Sample provenance: CyStack Threat Intelligence collection, scrubbed for public research

Recognition anchors:

- Stable markers: `[Software]`
- Field labels: `Antivirus`, `Computer Name`, `Display Resolution`, `Local Time`, `User Name`, `Windows`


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
