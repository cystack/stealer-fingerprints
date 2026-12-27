# CSMacBareAgentIdStealer

## Overview / Tổng quan

### English

CSMacBareAgentIdStealer is a CyStack-coined identifier for a
framing-banner-stripped macOS `System.txt` panel observed
inside `Secret StarLink #<N> (TG @ArhontNEW).rar` reseller
packs at `Secret StarLink #<N> (TG @ArhontNEW)/[<CC>]<IPv4> (TG @ArhontNEW)/System.txt` victim folders.

The body is the same compact custom-harvester dossier the
sibling `CSBugattiCloudMacStealer` and
`CSBradMaxAgentIdMacStealer` parsers claim: a `Build Tag:` /
`External IP:` / `Country:` pre-geo block, a bare `System Info` sub-header, an identity block carrying the distinctive
`Agent ID: <16-hex>` per-victim session identifier plus
`Username:`, `Hostname:` (Bonjour `<name>.local`),
bare-semver `OS Version:`, IANA `Timezone:`, and JSON-array
`Languages:`, and a terse `Hardware:` block with four
4-space-indented children (`GPU:`, `CPU Cores:`, `RAM: <N> GB`, `Screen: <WxH>`). It is stripped of the `=== System Info ===` triple-equals framing line that both sibling
parsers require on the first body line, and carries no `SHub Stealer` self-identification banner.

The terse four-field `Hardware:` block plus the plaintext
`Agent ID:` 16-hex line diverge sharply from every
registered macOS stealer: SHub, Phexia, MacSync / mac.c,
Cthulhu, AMOS, Banshee, and Odyssey all ship the verbose
`system_profiler SPSoftwareDataType` / `SPHardwareDataType`
/ `SPDisplaysDataType` output with `System Software Overview` / `Hardware Overview` / `Model Identifier` /
`Chip` / `Hardware UUID` / `Serial Number` wrappers. The
compact builder indicates a lightweight custom harvester
rather than a `system_profiler` pipe.

Family attribution stays CyStack-coined (Case C) pending a
published mapping. The compact `Build Tag` + `Agent ID` +
terse `Hardware:` macOS builder is not attributed by any
curated CTI vendor or community catalogue (same survey
outcome documented for the sibling `CSBugattiCloudMacStealer`
and `CSBradMaxAgentIdMacStealer` parsers, which cover the
banner-bearing variants of this builder redistributed by
other Telegram channels). HEROIC darkhive-breaches attests
the `@ArhontNEW` / `Secret StarLink` log-reseller portfolio
but names only the distributor, not the underlying stealer
family.

### Tiếng Việt

CSMacBareAgentIdStealer là một định danh do CyStack đặt tên cho một bảng điều khiển (panel) macOS `System.txt` đã bị tước bỏ banner khung, được quan sát bên trong các gói bán lại `Secret StarLink #<N> (TG @ArhontNEW).rar` tại các thư mục nạn nhân `Secret StarLink #<N> (TG @ArhontNEW)/[<CC>]<IPv4> (TG @ArhontNEW)/System.txt`.

Phần thân là cùng một "hồ sơ" (dossier) harvester tùy chỉnh dạng gọn mà các bộ phân tích (parser) liên quan `CSBugattiCloudMacStealer` và `CSBradMaxAgentIdMacStealer` cũng tuyên bố: một khối pre-geo `Build Tag:` / `External IP:` / `Country:`, một tiêu đề phụ `System Info` trần trụi, một khối danh tính mang định danh phiên theo từng nạn nhân `Agent ID: <16-hex>` đặc trưng cùng với `Username:`, `Hostname:` (Bonjour `<name>.local`), phiên bản semver trần `OS Version:`, múi giờ IANA `Timezone:`, và mảng JSON `Languages:`, cùng một khối `Hardware:` ngắn gọn với bốn thành phần con thụt lề 4 khoảng trắng (`GPU:`, `CPU Cores:`, `RAM: <N> GB`, `Screen: <WxH>`). Mẫu này đã bị tước bỏ dòng khung ba dấu bằng `=== System Info ===` mà cả hai bộ phân tích liên quan yêu cầu phải có ở dòng đầu tiên của phần thân, và không mang banner tự nhận diện `SHub Stealer`.

Khối `Hardware:` ngắn gọn với bốn trường cùng với dòng `Agent ID:` 16 ký tự hex dạng văn bản thuần khác biệt rõ rệt so với mọi mã độc đánh cắp thông tin macOS đã được đăng ký: SHub, Phexia, MacSync / mac.c, Cthulhu, AMOS, Banshee và Odyssey đều tạo dữ liệu đầu ra dạng `system_profiler SPSoftwareDataType` / `SPHardwareDataType` / `SPDisplaysDataType` chi tiết với các khung bọc `System Software Overview` / `Hardware Overview` / `Model Identifier` / `Chip` / `Hardware UUID` / `Serial Number`. Trình xây dựng (builder) gọn nhẹ này cho thấy đây là một harvester tùy chỉnh nhẹ, không phải một luồng dữ liệu `system_profiler`.

Việc quy kết họ mã độc vẫn do CyStack đặt tên (Case C) cho đến khi có bản ánh xạ được công bố chính thức. Trình xây dựng macOS gọn nhẹ kết hợp `Build Tag` + `Agent ID` + khối `Hardware:` ngắn gọn không được bất kỳ nhà cung cấp hay danh mục cộng đồng CTI nào quy kết (kết quả khảo sát tương tự cũng được ghi nhận đối với các bộ phân tích liên quan `CSBugattiCloudMacStealer` và `CSBradMaxAgentIdMacStealer`, vốn bao phủ các biến thể mang banner của trình xây dựng này được phân phối lại bởi các kênh Telegram khác). HEROIC darkhive-breaches xác nhận danh mục bán lại nhật ký `@ArhontNEW` / `Secret StarLink` nhưng chỉ nêu tên đối tượng phân phối, chứ không nêu tên họ mã độc đánh cắp thông tin bên dưới.

## Research status / Trạng thái nghiên cứu

- Classification / Phân loại: **CyStack tracking name / Tên theo dõi do CyStack đặt**
- Attribution confidence: **unknown**
- Aliases: `Banner-stripped @ArhontNEW macOS System.txt`, `Secret StarLink Build-Tag + Agent-ID macOS panel`, `Framing-less compact macOS Build Tag / Agent ID dossier`
- Variants observed: **1**
- CyStack observations represented: **1**

## What it targets / Mục tiêu thường gặp

| English | Tiếng Việt |
|---|---|
| Panel build tag | Thẻ phiên bản build của panel |
| Per-victim session identifier (`Agent ID:` 16-hex) | Định danh phiên theo từng nạn nhân (`Agent ID:` 16 ký tự hex) |
| Victim public IP and 2-letter country code | Địa chỉ IP công cộng của nạn nhân và mã quốc gia gồm 2 ký tự |
| macOS user account name | Tên tài khoản người dùng macOS |
| Bonjour-style fully qualified local hostname | Tên máy cục bộ đầy đủ theo định dạng Bonjour |
| macOS semantic version | Phiên bản macOS dạng semantic |
| IANA timezone identifier | Định danh múi giờ IANA |
| BCP-47 locale list | Danh sách locale theo BCP-47 |
| GPU product name, CPU core count | Tên sản phẩm GPU, số nhân CPU |
| Installed RAM (GB) | Dung lượng RAM đã cài đặt (GB) |
| Primary display resolution | Độ phân giải màn hình chính |

## Detection notes / Ghi chú nhận diện

### English

Fingerprint requires the `Build Tag:` AND `Agent ID:` body
keys AND the absence of the `=== System Info ===` framing
line AND the absence of the `SHub Stealer` banner literal.
The two positive anchors admit the compact-body builder;
the two negative anchors defer every framing-banner-bearing
sample to the SHub / Bugatti / BRADMAX parsers so dispatch
stays deterministic regardless of registration order. The
`Agent ID:` 16-hex value is a per-victim session pivot; the
`Build Tag:` short code buckets samples by panel build.

### Tiếng Việt

Việc nhận diện dấu vết đòi hỏi phải có cả hai khóa thân dữ liệu `Build Tag:` VÀ `Agent ID:`, VÀ không có dòng khung `=== System Info ===`, VÀ không có chuỗi literal banner `SHub Stealer`. Hai mỏ neo (anchor) dương tính cho phép xác nhận trình xây dựng dạng thân gọn này; hai mỏ neo âm tính sẽ chuyển mọi mẫu có mang banner khung sang các bộ phân tích SHub / Bugatti / BRADMAX, nhờ đó việc phân luồng (dispatch) luôn mang tính xác định bất kể thứ tự đăng ký. Giá trị `Agent ID:` 16 ký tự hex là điểm xoay (pivot) phiên theo từng nạn nhân; mã ngắn `Build Tag:` phân nhóm các mẫu theo phiên bản build của panel.

## Observed log variants

### `v_a8e2feb86c05a482eadc3692bead1517`

- Format ID: `cs-mac-bare-agent-id-stealer`
- Observed filenames: `System.txt`
- Panel brand: -
- Distribution channel: -
- Attribution confidence: **unknown**
- Historical records represented: **1**
- Representative sample: [open sample](samples/v_a8e2feb86c05a482eadc3692bead1517/System.txt)
- Sample SHA-256: `f42525097599e6d97e31eaf3822f495d1fd2e24abd7c4296b79871aaf5702e98`
- Sample provenance: CyStack Threat Intelligence collection, scrubbed for public research

Recognition anchors:

- Stable markers: `Hardware:`
- Field labels: `Agent ID`, `Build Tag`, `Country`, `CPU Cores`, `External IP`, `GPU`, `Hardware`, `Hostname`, `Languages`, `OS Version`, `RAM`, `Screen`, `Timezone`, `Username`


## MITRE ATT&CK

| Technique | English | Tiếng Việt |
|---|---|---|
| [T1082](https://attack.mitre.org/techniques/T1082/) | System Information Discovery | Dò tìm thông tin hệ thống |
| [T1033](https://attack.mitre.org/techniques/T1033/) | System Owner/User Discovery | Xác định chủ sở hữu/người dùng hệ thống |
| [T1016](https://attack.mitre.org/techniques/T1016/) | System Network Configuration Discovery | Dò tìm cấu hình mạng hệ thống |
| [T1124](https://attack.mitre.org/techniques/T1124/) | System Time Discovery | Xác định thời gian hệ thống |
| [T1005](https://attack.mitre.org/techniques/T1005/) | Data from Local System | Dữ liệu từ hệ thống cục bộ |

## Related catalog profiles

- [CSBugattiCloudMacStealer](../cs-bugatti-cloud-mac-stealer/)
- [CSBradMaxAgentIdMacStealer](../cs-brad-max-agent-id-mac-stealer/)
- [CSMacBareGeoStealer](../cs-mac-bare-geo-stealer/)
- [SHub Stealer](../s-hub-stealer/)
- [MacSync](../mac-sync/)

## Observed distribution channels

- <https://t.me/ArhontNEW>

## Sources

- CyStack-observed log structure; no external family source recorded.

Machine-readable record: [family.json](family.json)
