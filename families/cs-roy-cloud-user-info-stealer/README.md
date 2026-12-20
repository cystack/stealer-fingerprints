# CSRoyCloudUserInfoStealer

## Overview / Tổng quan

### English

CSRoyCloudUserInfoStealer is a CyStack-coined identifier
for a minimal `UserInfo.txt` device summary that appears
under more than one decorative banner overlay. Observed
inside reseller packs distributed through the `HUNTER_CLOUD`
Telegram channel (archive name `@HUNTER_CLOUD BONUS <N> MIX ... <Mon> <DD> - <YYYY>`) at `<CC>_<HWID>/UserInfo.txt`
victim folders.

Three overlay styles are attested above the same device
body. The first is the RoyCloud fake-DRM "forensic notice"
banner: two `ROYCLOUD_<16-hex>` header lines with interleaved
zero-width code points (joiner, non-joiner, word-joiner)
inserted between characters as an antiscrape measure, a
block-drawing ASCII-art figlet, and a fancy-Unicode legalese
stub rendering "FORENSIC ORIGIN: ROYCLOUD SECURITY DIVISION",
"This file carries a unique digital signature", a
"Verification Hash" hex string, and "ANY ATTEMPT TO REMOVE
THIS NOTICE IS A FEDERAL OFFENSE" in mathematical / enclosed
/ homoglyph characters. The second is a plain block-drawing
ASCII-art figlet of a two-word slogan followed by an
80-column `=` rule, carrying no ROYCLOUD token at all. The
third carries no banner and no rule at all — just the five
bare field lines. The ROYCLOUD panel brand is surfaced only
when the zero-width-stripped header token is present; under
the two unbranded overlays the panel brand is left unset
rather than guessed. When present, the `ROYCLOUD_<hex>`
token is the only reliable ASCII anchor; the hex rotates per
sample.

The device body is an unusually compact five-field block —
`IP`, `PC` (bare hostname label), `OS` (with build number
and architecture), `CPU`, `GPU` — with no HWID, RAM, user,
timezone, or antivirus fields. This field vocabulary matches
no canonical stealer layout: not the dash-prefixed Lumma
shape, not Redline's `FileLocation:` / `Hardwares:` block,
not the XFiles `CPU (Processor):` key, and not the Aura
bracketed-section render. It is a third, disjoint RoyCloud
reseller body shape alongside the bare-KV `Info.txt` panel
(`Execution Path:` / `Installed RAM:` field pair) and the
Aura-repack `System.txt` panel (`[System Info]` /
`[Hardware]` bracketed sections).

Family attribution is provisional. The ROYCLOUD panel brand
has no curated threat-intel writeup and does not appear in
any Telegram aggregator index, and the five-field device
summary is too
generic to pin an underlying builder. The HUNTER_CLOUD
distribution channel is attested only as a Telegram reseller
of stealer logs by breach-aggregation reporting;
the channel reships multiple unrelated builders, so it does
not establish lineage for this body.

### Tiếng Việt

CSRoyCloudUserInfoStealer là tên định danh do CyStack đặt cho một bản tóm tắt thiết bị tối giản `UserInfo.txt` xuất hiện dưới nhiều lớp phủ banner trang trí khác nhau. Dấu vết này được ghi nhận bên trong các gói bán lại được phát tán qua kênh Telegram `HUNTER_CLOUD` (tên lưu trữ `@HUNTER_CLOUD BONUS <N> MIX ... <Mon> <DD> - <YYYY>`) tại các thư mục nạn nhân `<CC>_<HWID>/UserInfo.txt`.

Có ba kiểu lớp phủ được ghi nhận bên trên cùng một phần thân thiết bị. Kiểu thứ nhất là banner "thông báo giám định" giả-DRM của RoyCloud: hai dòng tiêu đề `ROYCLOUD_<16-hex>` có xen kẽ các mã điểm độ rộng bằng không (joiner, non-joiner, word-joiner) chèn giữa các ký tự như một biện pháp chống thu thập dữ liệu, một hình vẽ figlet ASCII-art dạng khối, và một đoạn văn bản pháp lý kiểu Unicode cách điệu hiển thị "FORENSIC ORIGIN: ROYCLOUD SECURITY DIVISION", "This file carries a unique digital signature", một chuỗi hex "Verification Hash", và "ANY ATTEMPT TO REMOVE THIS NOTICE IS A FEDERAL OFFENSE" bằng các ký tự toán học / được bao khung / đồng dạng (homoglyph). Kiểu thứ hai là một hình vẽ figlet ASCII-art dạng khối đơn giản gồm một khẩu hiệu hai từ, theo sau là một đường kẻ `=` 80 cột, không mang bất kỳ token ROYCLOUD nào. Kiểu thứ ba không có banner và cũng không có đường kẻ nào — chỉ gồm năm dòng trường dữ liệu trần. Thương hiệu bảng điều khiển ROYCLOUD chỉ được xác định khi token tiêu đề (sau khi loại bỏ các mã điểm độ rộng bằng không) hiện diện; đối với hai lớp phủ không mang thương hiệu, trường thương hiệu bảng điều khiển được để trống thay vì suy đoán. Khi hiện diện, token `ROYCLOUD_<hex>` là điểm neo ASCII đáng tin cậy duy nhất; chuỗi hex thay đổi theo từng mẫu.

Phần thân thiết bị là một khối năm trường bất thường gọn nhẹ — `IP`, `PC` (nhãn tên máy trần), `OS` (kèm số build và kiến trúc), `CPU`, `GPU` — không có các trường HWID, RAM, người dùng, múi giờ, hay phần mềm diệt virus. Tập hợp trường này không khớp với bất kỳ cấu trúc dữ liệu stealer tiêu chuẩn nào: không phải cấu trúc dữ liệu Lumma có tiền tố gạch ngang, không phải khối `FileLocation:` / `Hardwares:` của Redline, không phải khóa `CPU (Processor):` của XFiles, và cũng không phải cách hiển thị theo mục đóng ngoặc vuông của Aura. Đây là một cấu trúc dữ liệu thân bản bán lại RoyCloud thứ ba, tách biệt, bên cạnh bảng điều khiển `Info.txt` dạng KV trần (cặp trường `Execution Path:` / `Installed RAM:`) và bảng điều khiển đóng gói lại Aura `System.txt` (các mục đóng ngoặc vuông `[System Info]` / `[Hardware]`).

Việc quy kết họ mã độc chỉ mang tính tạm thời. Thương hiệu bảng điều khiển ROYCLOUD chưa có bài phân tích tình báo đe dọa chuyên sâu nào được biên soạn và không xuất hiện trong bất kỳ chỉ mục tổng hợp Telegram nào, và bản tóm tắt thiết bị năm trường quá chung chung để xác định builder nền tảng. Kênh phát tán HUNTER_CLOUD chỉ được ghi nhận là một kênh bán lại nhật ký stealer trên Telegram theo báo cáo tổng hợp rò rỉ dữ liệu; kênh này phát tán lại nhiều builder không liên quan khác, nên không xác lập được mối liên hệ nguồn gốc cho phần thân này.

## Research status / Trạng thái nghiên cứu

- Classification / Phân loại: **CyStack tracking name / Tên theo dõi do CyStack đặt**
- Attribution confidence: **unknown**
- Aliases: `RoyCloud minimal UserInfo.txt panel`, `ROYCLOUD forensic-notice IP/PC/OS/CPU/GPU summary`, `HUNTER_CLOUD figlet-banner UserInfo.txt summary`
- Variants observed: **1**
- CyStack observations represented: **1**

## What it targets / Mục tiêu thường gặp

| English | Tiếng Việt |
|---|---|
| Host metadata: hostname and public IP address | Thông tin máy: tên máy và địa chỉ IP công khai |
| OS fingerprint with build number and architecture | Dấu vân tay hệ điều hành kèm số build và kiến trúc |
| Hardware summary: CPU model and GPU model | Thông tin phần cứng: model CPU và model GPU |

## Detection notes / Ghi chú nhận diện

### English

Strip the zero-width joiner / non-joiner / word-joiner code
points, then claim on any of three anchors over the compact
`PC:` / `OS:` / `CPU:` / `GPU:` device-field block. The
first anchor is the `ROYCLOUD` panel self-watermark from the
header lines, with the `IP:` line optional; the watermark
alone is unique to the RoyCloud reseller, so pairing it with
the device-field block excludes a document that merely
quotes the banner literal. The second anchor, for the
bare-figlet overlay that carries no watermark, requires the
full `IP:` / `PC:` / `OS:` / `CPU:` / `GPU:` field set plus
the 80-column `=` rule that separates the figlet from the
body; the complete field set and the rule together keep the
unbranded path from claiming unrelated text. The third
anchor, for the banner-less overlay with no rule, requires
the body to be a pure device panel: every non-blank line is
one of the five device-field labels and all five are
present, so labels quoted among other prose do not match.
The two sibling RoyCloud panels decline: the `Info.txt`
panel requires the `Execution Path:` / `Installed RAM:`
field pair, and the Aura `System.txt` panel requires the
`[System Info]` / `[Hardware]` bracketed section headers.

### Tiếng Việt

Loại bỏ các mã điểm joiner / non-joiner / word-joiner có độ rộng bằng không, sau đó xác nhận dựa trên một trong ba điểm neo trên khối trường thiết bị gọn nhẹ `PC:` / `OS:` / `CPU:` / `GPU:`. Điểm neo thứ nhất là dấu watermark tự nhận diện của bảng điều khiển `ROYCLOUD` từ các dòng tiêu đề, với dòng `IP:` là tùy chọn; riêng watermark này là duy nhất đối với bên bán lại RoyCloud, nên khi kết hợp với khối trường thiết bị sẽ loại trừ được những tài liệu chỉ trích dẫn nguyên văn banner. Điểm neo thứ hai, dành cho lớp phủ figlet trần không có watermark, yêu cầu đầy đủ tập trường `IP:` / `PC:` / `OS:` / `CPU:` / `GPU:` cùng đường kẻ `=` 80 cột ngăn cách figlet với phần thân; tập trường đầy đủ cùng đường kẻ này giúp tránh việc đường dẫn không mang thương hiệu nhận nhầm văn bản không liên quan. Điểm neo thứ ba, dành cho lớp phủ không banner và không đường kẻ, yêu cầu phần thân phải là một bảng điều khiển thiết bị thuần túy: mọi dòng không trống phải là một trong năm nhãn trường thiết bị và cả năm trường đều phải hiện diện, nhờ đó các nhãn được trích dẫn lẫn trong văn bản khác sẽ không khớp. Hai bảng điều khiển RoyCloud liên quan sẽ không khớp: bảng điều khiển `Info.txt` yêu cầu cặp trường `Execution Path:` / `Installed RAM:`, còn bảng điều khiển Aura `System.txt` yêu cầu các tiêu đề mục đóng ngoặc vuông `[System Info]` / `[Hardware]`.

## Observed log variants

### `v_7a70993868c991ee948f0bcbf5764171`

- Format ID: `cs-roycloud-userinfo-stealer`
- Observed filenames: `UserInfo.txt`
- Panel brand: `RoyCloud`
- Distribution channel: -
- Attribution confidence: **unknown**
- Historical records represented: **1**
- Representative sample: [open sample](samples/v_7a70993868c991ee948f0bcbf5764171/UserInfo.txt)
- Sample SHA-256: `f136188e7aace859e166214112b59e57a3709329046ac374a0c162fd5337bb8a`
- Sample provenance: CyStack Threat Intelligence collection, scrubbed for public research

Recognition anchors:

- Stable markers: -
- Field labels: `CPU`, `GPU`, `IP`, `OS`, `PC`


## MITRE ATT&CK

| Technique | English | Tiếng Việt |
|---|---|---|
| [T1082](https://attack.mitre.org/techniques/T1082/) | System Information Discovery | Dò tìm thông tin hệ thống |
| [T1005](https://attack.mitre.org/techniques/T1005/) | Data from Local System | Dữ liệu từ hệ thống cục bộ |

## Related catalog profiles

- [CSRoyCloudInfoStealer](../cs-roy-cloud-info-stealer/)

## Related external families

- `cs-roycloud-aura-stealer`

## Sources

- CyStack-observed log structure; no external family source recorded.

Machine-readable record: [family.json](family.json)
