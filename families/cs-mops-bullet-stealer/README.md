# CSMopsBulletStealer

## Overview / Tổng quan

### English

CSMopsBulletStealer is a CyStack-coined identifier for a
`System.txt` panel observed inside multi-builder Telegram
reseller packs, rendered beneath a homoglyph and zero-width
obfuscated `ROYCLOUD` "SYSTEM INTEGRITY COMPROMISED" legal
notice banner. The body is a flat dash-bullet identity and
hardware block in which every field starts with a `-` prefix
at column 0, led by a three-line reseller preamble: a
`- Mops Stealer V<N>:` panel-build self-label (V2 and V3
observed), a `- Lid:` numeric license id, and a
`- Configuration: @<handle>` operator footer.

The identity block carries `- System Installed:`,
`- Local Date:`, `- Time Zone:`, `- Computer:`, `- User:`,
`- Language:`, `- Anti Virus:` (space between the two words),
a short numeric `- HWID:`, `- RAM Size:` with a spaced GB
unit, a two-key `- CPU Threads:` / `- CPU Cores:` split with
no CPU product-name field, `- GPU:`, `- Display resolution:`,
`- IP Address:`, `- Time Save Log:` (ISO-ish save timestamp)
and `- Country:`. There is no operating-system field in this
shape, so the OS slot stays empty.

Family attribution is provisional pending a published
threat-intel mapping. No surveyed curated vendor or community
catalogue documents a builder emitting this dash-bullet
`- Mops Stealer V<N>:` plus `- Lid:` plus `- Time Save Log:`
vocabulary. The only `MopsStealer` in curated reporting is an
unrelated campaign family distributed through trojanized
AI-coding tools and a renamed Notepad++ updater component — a
different delivery chain and body shape with no established
lineage to this reseller log panel, so that report is not
treated as attribution evidence. The two-key CPU split (cores
and threads only, no product name) is not the canonical Lumma
four-key split, so a Lumma attribution is not supported by
the body either; canonical Redline and Vidar vocabulary
(`Operation System:` typo, `MachineID` UUID, `AV:`) is also
absent.

### Tiếng Việt

CSMopsBulletStealer là định danh do CyStack đặt cho một bảng điều khiển `System.txt` được quan sát bên trong các bộ bán lại (reseller pack) đa builder trên Telegram, hiển thị bên dưới một biểu ngữ thông báo pháp lý "SYSTEM INTEGRITY COMPROMISED" bị làm rối bằng homoglyph và ký tự có độ rộng bằng không `ROYCLOUD`. Phần nội dung là một khối định danh và phần cứng dạng gạch đầu dòng (dash-bullet) phẳng, trong đó mọi trường đều bắt đầu bằng tiền tố `-` tại cột 0, dẫn đầu bởi một đoạn mở đầu ba dòng của bên bán lại: một tự-nhãn phiên bản panel `- Mops Stealer V<N>:` (đã quan sát thấy V2 và V3), một mã số giấy phép dạng số `- Lid:`, và một dòng chân trang đối tượng vận hành `- Configuration: @<handle>`.

Khối định danh mang `- System Installed:`, `- Local Date:`, `- Time Zone:`, `- Computer:`, `- User:`, `- Language:`, `- Anti Virus:` (có khoảng trắng giữa hai từ), một `- HWID:` dạng số ngắn, `- RAM Size:` với đơn vị GB có khoảng trắng, một cấu trúc hai khóa `- CPU Threads:` / `- CPU Cores:` không có trường tên sản phẩm CPU, `- GPU:`, `- Display resolution:`, `- IP Address:`, `- Time Save Log:` (dấu thời gian lưu dạng gần giống ISO) và `- Country:`. Cấu trúc dữ liệu này không có trường hệ điều hành, nên ô hệ điều hành luôn trống.

Việc quy kết họ mã độc vẫn mang tính tạm thời, chờ một bản ánh xạ threat-intel được công bố. Không có danh mục nào của nhà cung cấp hay cộng đồng được khảo sát trong số các nguồn đã tuyển chọn ghi nhận một builder tạo dữ liệu đầu ra theo từ vựng gạch đầu dòng gồm `- Mops Stealer V<N>:`, `- Lid:` và `- Time Save Log:` này. `MopsStealer` duy nhất trong các báo cáo đã tuyển chọn là một họ mã độc chiến dịch không liên quan, được phân phối qua các công cụ lập trình AI bị cấy trojan và một thành phần cập nhật Notepad++ bị đổi tên — một chuỗi phân phối và cấu trúc dữ liệu nội dung khác, không có dòng dõi đã được xác lập với bảng log của bên bán lại này, do đó báo cáo đó không được coi là chứng cứ quy kết. Cấu trúc CPU hai khóa (chỉ gồm số lõi và số luồng, không có tên sản phẩm) không phải là cấu trúc bốn khóa đặc trưng (canonical) của Lumma, nên phần nội dung cũng không hỗ trợ việc quy kết cho Lumma; từ vựng đặc trưng của Redline và Vidar (lỗi chính tả `Operation System:`, UUID `MachineID`, `AV:`) cũng không xuất hiện.

## Research status / Trạng thái nghiên cứu

- Classification / Phân loại: **CyStack tracking name / Tên theo dõi do CyStack đặt**
- Attribution confidence: **unknown**
- Aliases: `Mops Stealer dash-bullet panel`, `ROYCLOUD SYSTEM INTEGRITY COMPROMISED banner`
- Variants observed: **1**
- CyStack observations represented: **1**

## What it targets / Mục tiêu thường gặp

| English | Tiếng Việt |
|---|---|
| Browser saved credentials and cookies | Thông tin xác thực và cookie đã lưu trong trình duyệt |
| Crypto wallet extensions and desktop clients | Tiện ích mở rộng và ứng dụng desktop của ví tiền mã hóa |
| System hardware and locale inventory | Thông tin phần cứng hệ thống và vùng miền (locale) |

## Detection notes / Ghi chú nhận diện

### English

Requires three dash-bullet anchors line-anchored at column 0:
`- Mops Stealer V` (the prefix of the V2 / V3 build label),
`- Lid:`, and `- HWID:`. The `- Mops Stealer V` plus `- Lid:`
pair is the reseller preamble unique to this panel; pairing
it with `- HWID:` keeps a stray mention of the labels from
false-claiming. Bodies carrying a `Version: Russia 34`
self-id or a `russia34.com` / `russia34.eth` channel literal
are the russia34.com reseller re-up of a Mops bullet body and
are excluded so the two formats never double-claim. The
obfuscated ROYCLOUD banner glyphs vary per sample and are not
used as an anchor.

### Tiếng Việt

Yêu cầu ba điểm neo gạch đầu dòng được cố định tại cột 0: `- Mops Stealer V` (tiền tố của nhãn phiên bản build V2 / V3), `- Lid:` và `- HWID:`. Cặp `- Mops Stealer V` cùng `- Lid:` là đoạn mở đầu của bên bán lại, chỉ xuất hiện riêng ở panel này; kết hợp nó với `- HWID:` giúp tránh việc một lần nhắc đến các nhãn này một cách ngẫu nhiên dẫn tới nhận diện sai (false-claiming). Các nội dung mang tự-nhãn `Version: Russia 34` hoặc chuỗi ký tự kênh `russia34.com` / `russia34.eth` là bản phát lại (re-up) của bên bán lại russia34.com cho nội dung dạng bullet của Mops, và bị loại trừ để hai định dạng này không bao giờ cùng được nhận diện trùng lặp. Các ký tự biểu ngữ ROYCLOUD bị làm rối thay đổi theo từng mẫu và không được dùng làm điểm neo.

## Observed log variants

### `v_0daf049a5cbf922618f84bfb50f95021`

- Format ID: `cs-mops-bullet-stealer`
- Observed filenames: `System.txt`
- Panel brand: `Mops Stealer`
- Distribution channel: -
- Attribution confidence: **unknown**
- Historical records represented: **1**
- Representative sample: [open sample](samples/v_0daf049a5cbf922618f84bfb50f95021/System.txt)
- Sample SHA-256: `00b21a5c361283fce58605504f3da7da29011fe567b60b798d118645911abaf1`
- Sample provenance: CyStack Threat Intelligence collection, scrubbed for public research

Recognition anchors:

- Stable markers: `Mops Stealer`
- Field labels: `Anti Virus`, `Computer`, `Configuration`, `Country`, `CPU Cores`, `CPU Threads`, `Display resolution`, `HWID`, `IP Address`, `Language`, `Lid`, `Local Date`, `Mops Stealer V3`, `RAM Size`, `System Installed`, `Time Save Log`, `Time Zone`, `User`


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
