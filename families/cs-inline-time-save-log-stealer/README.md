# CSInlineTimeSaveLogStealer

## Overview / Tổng quan

### English

CSInlineTimeSaveLogStealer is a CyStack-coined identifier for
an inline single-line `System.txt` device dossier observed in
multi-builder Telegram reseller packs. It belongs to the same
`Time Save Log:` panel lineage as several related dossiers, but
this re-up is rendered with every inter-word space and record
break stripped, collapsing the whole report onto one physical
line. The field vocabulary opens with a bare `Version:`
operating-system product and build string (the OS line is not
bulleted and carries no `OS Version` label), followed by
`System Installed:` (ISO install date), `Local Date:` (European
dot-date), `Time Zone:`, `Computer:`, `User:`, `Language:`,
`Anti Virus:`, a short numeric `HWID:`, `RAM Size:` with a
spaced unit, a `CPU Name:` product string paired with
`CPU Threads:` and `CPU Cores:`, `GPU:`, `Display resolution:`,
`IP Address:`, `Time Save Log:` (ISO save timestamp) and
`Country:`.

The presence of a `CPU Name:` product line and a bare
un-bulleted `Version:` OS header distinguishes this shape from
the dash-bullet relatives in the lineage, which bullet every
field, omit the CPU product name, and either leave the OS slot
empty or carry a labelled `OS Version` line instead. The reship
handle appears in the victim-folder path, and the same shape is
observed under the same reseller pack family that re-ships many
distinct builders in a collapsed one-line form.

Family attribution is provisional pending a published
threat-intel mapping. No surveyed curated vendor or community
catalogue documents a family emitting this `Time Save Log:`
vocabulary, and the reship handle carries no independent
attestation. The CPU split pairs a product name with separate
core and thread counts rather than the canonical Lumma
four-key split, so a Lumma attribution is not supported;
canonical Redline and Vidar vocabulary (`Operation System:`
typo, `MachineID` UUID, `AV:`) is also absent.

### Tiếng Việt

CSInlineTimeSaveLogStealer là tên định danh do CyStack đặt cho một báo cáo hồ sơ thiết bị dạng một dòng, được rút gọn (inline single-line) `System.txt` quan sát thấy trong các gói bán lại đa trình đóng gói (multi-builder) trên Telegram. Dấu vết này thuộc cùng dòng họ panel `Time Save Log:` với nhiều hồ sơ liên quan khác, nhưng bản re-up này được trình bày với mọi khoảng trắng giữa các từ và ký tự xuống dòng bị loại bỏ, nén toàn bộ báo cáo thành một dòng vật lý duy nhất. Từ vựng trường dữ liệu bắt đầu bằng một chuỗi sản phẩm và chuỗi số build hệ điều hành `Version:` trần (dòng OS không có dấu gạch đầu dòng và không mang nhãn `OS Version`), tiếp theo là `System Installed:` (ngày cài đặt theo chuẩn ISO), `Local Date:` (ngày theo định dạng châu Âu dùng dấu chấm), `Time Zone:`, `Computer:`, `User:`, `Language:`, `Anti Virus:`, một `HWID:` dạng số ngắn, `RAM Size:` với đơn vị có khoảng trắng, một chuỗi sản phẩm `CPU Name:` đi kèm `CPU Threads:` và `CPU Cores:`, `GPU:`, `Display resolution:`, `IP Address:`, `Time Save Log:` (dấu thời gian lưu theo chuẩn ISO) và `Country:`.

Sự xuất hiện của dòng sản phẩm `CPU Name:` và tiêu đề OS `Version:` trần không có dấu gạch đầu dòng giúp phân biệt cấu trúc dữ liệu này với các cấu trúc dữ liệu liên quan dùng dấu gạch đầu dòng (dash-bullet) trong cùng dòng họ, vốn đánh dấu gạch đầu dòng cho mọi trường, bỏ qua tên sản phẩm CPU, và hoặc để trống ô OS hoặc mang dòng `OS Version` có nhãn thay thế. Handle reship xuất hiện trong đường dẫn thư mục nạn nhân, và cùng cấu trúc dữ liệu này được quan sát thấy trong cùng dòng họ gói bán lại vốn tái phát hành nhiều trình đóng gói (builder) khác nhau dưới dạng một dòng bị nén.

Việc quy kết họ mã độc vẫn mang tính tạm thời, chờ một ánh xạ thông tin tình báo về mối đe dọa được công bố. Không có danh mục được tuyển chọn nào từ nhà cung cấp hoặc cộng đồng được khảo sát ghi nhận một họ mã độc tạo dữ liệu đầu ra với từ vựng `Time Save Log:` này, và handle reship không mang theo bất kỳ xác thực độc lập nào. Cách tách CPU ghép một tên sản phẩm với số nhân và số luồng riêng biệt thay vì cách tách bốn khóa đặc trưng của Lumma, do đó việc quy kết cho Lumma không được hỗ trợ; từ vựng đặc trưng của Redline và Vidar (lỗi chính tả `Operation System:`, UUID `MachineID`, `AV:`) cũng không xuất hiện.

## Research status / Trạng thái nghiên cứu

- Classification / Phân loại: **CyStack tracking name / Tên theo dõi do CyStack đặt**
- Attribution confidence: **unknown**
- Aliases: `Inline single-line Time Save Log panel`
- Variants observed: **1**
- CyStack observations represented: **1**

## What it targets / Mục tiêu thường gặp

| English | Tiếng Việt |
|---|---|
| Browser saved credentials and cookies | Thông tin xác thực và cookie đã lưu trên trình duyệt |
| Crypto wallet extensions and desktop clients | Tiện ích mở rộng và ứng dụng desktop ví tiền mã hóa |
| System hardware and locale inventory | Thông tin phần cứng hệ thống và thiết lập vùng miền |

## Detection notes / Ghi chú nhận diện

### English

The report arrives as one physical line with all whitespace
and record breaks removed, so word boundaries are gone. The
reliable anchors are the collapsed label substrings
`TimeSaveLog:`, `AntiVirus:`, `CPUName:` and a leading or
dash-preceded `Version:`. Bodies that keep a dash-bullet
layout, a labelled `OS Version` line, a `Lid:` plus
`Configuration:` preamble, or a `Secret StarLink` brand footer
belong to a sibling profile and are excluded so the inline form
never overlaps a bulleted sibling. A `Version: Russia 34`
self-watermark or a russia34 panel domain also excludes the
body.

### Tiếng Việt

Báo cáo xuất hiện dưới dạng một dòng vật lý duy nhất với toàn bộ khoảng trắng và ký tự xuống dòng bị loại bỏ, do đó ranh giới giữa các từ không còn tồn tại. Các điểm neo đáng tin cậy là các chuỗi nhãn đã bị nén `TimeSaveLog:`, `AntiVirus:`, `CPUName:` và một `Version:` ở đầu dòng hoặc đứng sau dấu gạch ngang. Các nội dung vẫn giữ bố cục dạng gạch đầu dòng (dash-bullet), một dòng `OS Version` có nhãn, phần mở đầu gồm `Lid:` cộng với `Configuration:`, hoặc chân trang thương hiệu `Secret StarLink` đều thuộc một hồ sơ liên quan khác và bị loại trừ để đảm bảo cấu trúc dạng inline này không bao giờ trùng lặp với hồ sơ liên quan dùng dấu gạch đầu dòng. Dấu watermark tự đánh dấu `Version: Russia 34` hoặc tên miền panel russia34 cũng loại trừ nội dung đó.

## Observed log variants

### `v_e2f9892d79731f9e20a421efae097639`

- Format ID: `cs-inline-time-save-log-stealer`
- Observed filenames: `System.txt`
- Panel brand: -
- Distribution channel: -
- Attribution confidence: **unknown**
- Historical records represented: **1**
- Representative sample: [open sample](samples/v_e2f9892d79731f9e20a421efae097639/System.txt)
- Sample SHA-256: `5a0dc3474146e5728ec3a9d914f02dda57b45a3e50453c0a16cf706fd8297e96`
- Sample provenance: CyStack Threat Intelligence collection, scrubbed for public research

Recognition anchors:

- Stable markers: -
- Field labels: `Version`


## MITRE ATT&CK

| Technique | English | Tiếng Việt |
|---|---|---|
| [T1555](https://attack.mitre.org/techniques/T1555/) | Credentials from Password Stores | Thông tin xác thực từ kho mật khẩu |
| [T1555.003](https://attack.mitre.org/techniques/T1555/003/) | Credentials from Web Browsers | Thông tin xác thực từ trình duyệt web |
| [T1539](https://attack.mitre.org/techniques/T1539/) | Steal Web Session Cookie | Đánh cắp cookie phiên web |
| [T1005](https://attack.mitre.org/techniques/T1005/) | Data from Local System | Dữ liệu từ hệ thống cục bộ |
| [T1082](https://attack.mitre.org/techniques/T1082/) | System Information Discovery | Dò tìm thông tin hệ thống |
| [T1033](https://attack.mitre.org/techniques/T1033/) | System Owner/User Discovery | Xác định chủ sở hữu/người dùng hệ thống |
| [T1016](https://attack.mitre.org/techniques/T1016/) | System Network Configuration Discovery | Dò tìm cấu hình mạng hệ thống |
| [T1124](https://attack.mitre.org/techniques/T1124/) | System Time Discovery | Xác định thời gian hệ thống |
| [T1518.001](https://attack.mitre.org/techniques/T1518/001/) | Security Software Discovery | Dò tìm phần mềm bảo mật |

## Related catalog profiles

- None recorded.

## Sources

- CyStack-observed log structure; no external family source recorded.

Machine-readable record: [family.json](family.json)
