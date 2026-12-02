# CSCoresThreadsHardwareStealer

## Overview / Tổng quan

### English

CSCoresThreadsHardwareStealer is a CyStack-coined identifier
for an ultra-minimal `information.txt` device dossier observed
in multi-builder Telegram reseller packs. The body is a flat
four-field `Key: Value` header followed by two tight-bracket
sections. The header carries `User Name:`, `Display Resolution:`, `Local Time:` (a European dot-date
`DD.MM.YYYY HH:MM:SS`) and `Antivirus:`. A `[Hardware]`
section then lists only `Cores:`, `Threads:` and `RAM:` with
no CPU product-name line, and a `[Software]` section lists
installed application names one per line with no indentation.

The dossier carries no network block (no public or local IP,
no country or city), no machine-identity preamble (no machine
identifier, globally-unique identifier, or hardware id), no
install-path or file-hash pair, and no operating-system line,
so the network, identity and operating-system slots stay
empty. The reseller handle appears only in the victim-folder
path, not in the body, and the same minimal shape is observed
under more than one reseller.

This variant is the bare-hardware form: its `[Hardware]`
section emits only core, thread and memory counts. A closely
related minimal panel emits the same four-field header and
bracket sections but adds a CPU product-name line inside
`[Hardware]`, and is tracked under its own profile. Two other
cataloged bracket-section panels whose hardware section is
likewise count-only are each gated on a marker this body
lacks — an operating-system line, or an install-path and
file-hash pair with a machine-identity preamble — so this form
falls through all of them.

Family attribution is provisional pending a published
threat-intel mapping. No surveyed curated vendor or community
catalogue documents a family emitting this minimal header over
a count-only `[Hardware]` / `[Software]` bracket-section pair,
and the layout carries no banner, self-label or channel string
to anchor an attribution on. The field vocabulary is generic
across stealer builders, so no canonical family can be
confirmed.

### Tiếng Việt

CSCoresThreadsHardwareStealer là một định danh do CyStack đặt cho một hồ sơ thiết bị `information.txt` cực kỳ tối giản được quan sát trong các bộ công cụ xây dựng đa năng (multi-builder) do các đối tượng bán lại phân phối trên Telegram. Phần nội dung là một tiêu đề `Key: Value` gồm bốn trường nằm trên một dòng, tiếp theo là hai phần nằm trong dấu ngoặc vuông sát nhau. Tiêu đề chứa `User Name:`, `Display Resolution:`, `Local Time:` (một `DD.MM.YYYY HH:MM:SS` theo kiểu ngày-chấm của châu Âu) và `Antivirus:`. Sau đó, một phần `[Hardware]` chỉ liệt kê `Cores:`, `Threads:` và `RAM:`, không có dòng tên sản phẩm CPU, và một phần `[Software]` liệt kê tên các ứng dụng đã cài đặt, mỗi tên trên một dòng, không có thụt lề.

Hồ sơ này không chứa khối thông tin mạng (không có IP công khai hoặc IP cục bộ, không có quốc gia hay thành phố), không có phần mở đầu định danh máy (không có mã định danh máy, mã định danh duy nhất toàn cục, hoặc id phần cứng), không có cặp đường dẫn cài đặt/mã băm tệp, và không có dòng hệ điều hành, do đó các vị trí dành cho thông tin mạng, định danh và hệ điều hành đều để trống. Tên của đối tượng bán lại chỉ xuất hiện trong đường dẫn thư mục nạn nhân, không xuất hiện trong phần nội dung, và cùng một cấu trúc dữ liệu tối giản này được quan sát dưới nhiều đối tượng bán lại khác nhau.

Biến thể này là dạng phần cứng trần (bare-hardware): phần `[Hardware]` của nó chỉ tạo dữ liệu đầu ra là số lượng core, thread và dung lượng bộ nhớ. Một bảng tối giản có liên quan chặt chẽ tạo dữ liệu đầu ra với cùng tiêu đề bốn trường và các phần trong dấu ngoặc vuông, nhưng bổ sung thêm một dòng tên sản phẩm CPU bên trong `[Hardware]`, và được theo dõi dưới hồ sơ riêng của nó. Hai bảng khác đã được phân loại có phần ngoặc vuông mà phần phần cứng cũng chỉ gồm số lượng (count-only) đều bị ràng buộc bởi một dấu hiệu mà hồ sơ này không có — một dòng hệ điều hành, hoặc một cặp đường dẫn cài đặt/mã băm tệp kèm phần mở đầu định danh máy — vì vậy dạng này không khớp với bất kỳ bảng nào trong số đó.

Việc quy kết họ mã độc vẫn còn là tạm thời, chờ một kết quả lập bản đồ tình báo đe dọa đã được công bố. Không có danh mục nào của các nhà cung cấp hoặc cộng đồng đã khảo sát ghi nhận một họ mã độc tạo dữ liệu đầu ra với tiêu đề tối giản này cùng cặp phần ngoặc vuông `[Hardware]` / `[Software]` chỉ gồm số lượng, và cấu trúc dữ liệu này không có banner, nhãn tự xưng hay chuỗi kênh nào để làm cơ sở cho việc quy kết. Từ vựng trường dữ liệu mang tính phổ quát giữa các công cụ xây dựng mã độc đánh cắp thông tin, do đó không thể xác nhận một họ mã độc chuẩn nào.

## Research status / Trạng thái nghiên cứu

- Classification / Phân loại: **CyStack tracking name / Tên theo dõi do CyStack đặt**
- Attribution confidence: **unknown**
- Aliases: `Minimal count-only Hardware information panel`
- Variants observed: **1**
- CyStack observations represented: **1**

## What it targets / Mục tiêu thường gặp

| English | Tiếng Việt |
|---|---|
| Browser saved credentials and cookies | Thông tin xác thực và cookie đã lưu trong trình duyệt |
| Crypto wallet extensions and desktop clients | Tiện ích mở rộng và ứng dụng desktop của ví tiền điện tử |
| System hardware and installed-software inventory | Danh sách kiểm kê phần cứng hệ thống và phần mềm đã cài đặt |

## Detection notes / Ghi chú nhận diện

### English

Requires nine line-anchored markers at column 0: `User Name:`,
`Display Resolution:`, `Local Time:`, `Antivirus:`,
`[Hardware]`, `[Software]`, `Cores:`, `Threads:` and `RAM:`.
The absence of a `Processor:` line inside `[Hardware]` is the
negative discriminator against the closely related panel that
carries a CPU product-name line. Bodies that also carry a
`Processor:` line, an operating-system line, or an
install-path plus file-hash pair with a machine-identity
preamble are a sibling layout and are excluded so this minimal
form never overlaps them.

### Tiếng Việt

Yêu cầu chín dấu hiệu nhận diện được gắn theo dòng tại cột 0: `User Name:`, `Display Resolution:`, `Local Time:`, `Antivirus:`, `[Hardware]`, `[Software]`, `Cores:`, `Threads:` và `RAM:`. Việc không có dòng `Processor:` bên trong `[Hardware]` là yếu tố phân biệt phủ định so với bảng có liên quan chặt chẽ mang dòng tên sản phẩm CPU. Các hồ sơ có kèm thêm dòng `Processor:`, dòng hệ điều hành, hoặc cặp đường dẫn cài đặt/mã băm tệp kèm phần mở đầu định danh máy thuộc một cấu trúc dữ liệu liên quan khác và bị loại trừ, để dạng tối giản này không bao giờ chồng lấp với chúng.

## Observed log variants

### `v_09dda09de6225068ab59dce7438502a8`

- Format ID: `cs-cores-threads-hardware-stealer`
- Observed filenames: `information.txt`
- Panel brand: -
- Distribution channel: -
- Attribution confidence: **unknown**
- Historical records represented: **1**
- Representative sample: [open sample](samples/v_09dda09de6225068ab59dce7438502a8/information.txt)
- Sample SHA-256: `ae16432c72ef222a83dd9448a59626da65be3eb82a5aed5911354bba94e1681f`
- Sample provenance: CyStack Threat Intelligence collection, scrubbed for public research

Recognition anchors:

- Stable markers: `[Hardware]`, `[Software]`
- Field labels: `Antivirus`, `Cores`, `Display Resolution`, `Local Time`, `RAM`, `Threads`, `User Name`, `VideoCard`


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
