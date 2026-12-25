# CSRedlineSupportStrippedStealer

## Overview / Tổng quan

### English

CSRedlineSupportStrippedStealer is a CyStack tracking name
for a whitespace-stripped canonical Redline
`UserInformation.txt`. Observed at
`<CC>_<IPv4>_<DD-MM-YY>/UserInformation.txt` victim folders
inside large dated aggregator packs. The body carries the
canonical REDLINE ASCII figlet banner (with its interior
spaces stripped) over the official `https://t.me/REDLINESUPPORT`
channel URL - Redline Stealer's advertised primary point of
contact per Recorded Future's 2021 malware profile -
followed by the full Redline-canonical field vocabulary
(`IP`, `FileLocation`, `UserName`, `Country`, `ZipCode`,
`Location`, `HWID`, `CurrentLanguage`, `ScreenSize`
(`{Width=,Height=}`), `TimeZone` (`(UTC+NN:NN)` caption),
`OperationSystem` Redline-typo, `UAC`, `ProcessElevation`,
`Logdate`, `AvailableKeyboardLayouts`, `Hardwares:` + `Name:`
entries, `Anti-Viruses:`), with every whitespace separator
removed from both keys (`Operation System:` →
`OperationSystem:`, `Current Language:` → `CurrentLanguage:`)
and values (`32631.44 MB or 34216542208 bytes` collapses to
`32631.44MBor34216542208bytes`).

Family attribution is canonical Redline. The official
`t.me/REDLINESUPPORT` channel URL identifies the stock
Redline builder (no reseller rebrand banner), and the
`FileLocation` / `Operation System` typo / `ScreenSize: {Width=,Height=}` / `Process Elevation` / `Hardwares:` +
`Name: Total of RAM, X MB or Y bytes` WMI dual-serialization
combination is Redline-canonical per SecurityScorecard's
Redline disassembly and Flare's Redline write-up. This is
the vanilla Redline builder, distinct from the @SNATCH_CLOUD
reseller's space-stripped Redline (which carries the
`redline_market_bot` sales URL plus a `BuildID:` operator
header) tracked under a separate profile.

### Tiếng Việt

CSRedlineSupportStrippedStealer là tên theo dõi của CyStack dành cho một biến thể Redline chuẩn `UserInformation.txt` đã bị loại bỏ khoảng trắng. Được ghi nhận tại `<CC>_<IPv4>_<DD-MM-YY>/UserInformation.txt` thư mục nạn nhân bên trong các gói tổng hợp lớn theo ngày. Phần thân mang biểu ngữ figlet ASCII REDLINE chuẩn (với các khoảng trắng bên trong đã bị loại bỏ) đè lên URL kênh `https://t.me/REDLINESUPPORT` chính thức - điểm liên hệ chính được quảng cáo của Redline Stealer theo hồ sơ mã độc năm 2021 của Recorded Future - theo sau là toàn bộ bộ từ vựng trường dữ liệu chuẩn của Redline (`IP`, `FileLocation`, `UserName`, `Country`, `ZipCode`, `Location`, `HWID`, `CurrentLanguage`, `ScreenSize` (`{Width=,Height=}`), `TimeZone` (chú thích `(UTC+NN:NN)`), lỗi chính tả `OperationSystem` đặc trưng của Redline, `UAC`, `ProcessElevation`, `Logdate`, `AvailableKeyboardLayouts`, `Hardwares:` + `Name:` mục, `Anti-Viruses:`), với mọi ký tự phân tách khoảng trắng bị loại bỏ khỏi cả khóa (`Operation System:` → `OperationSystem:`, `Current Language:` → `CurrentLanguage:`) lẫn giá trị (`32631.44 MB or 34216542208 bytes` bị rút gọn thành `32631.44MBor34216542208bytes`).

Quy kết họ mã độc là Redline chuẩn. URL kênh `t.me/REDLINESUPPORT` chính thức xác định đây là bộ công cụ xây dựng (builder) Redline nguyên bản (không có biểu ngữ đổi thương hiệu của nhà bán lại), và tổ hợp lỗi chính tả `FileLocation` / `Operation System` / `ScreenSize: {Width=,Height=}` / `Process Elevation` / `Hardwares:` + chuỗi serialization kép WMI `Name: Total of RAM, X MB or Y bytes` là đặc trưng chuẩn của Redline theo phân tích disassembly Redline của SecurityScorecard và bài viết của Flare về Redline. Đây là bộ công cụ xây dựng Redline nguyên bản (vanilla), khác với biến thể Redline bị loại bỏ khoảng trắng của nhà bán lại @SNATCH_CLOUD (mang URL bán hàng `redline_market_bot` cùng tiêu đề đối tượng vận hành `BuildID:`) được theo dõi trong một hồ sơ riêng.

## Research status / Trạng thái nghiên cứu

- Classification / Phân loại: **Family variant / Biến thể của một họ mã độc**
- Attribution confidence: **high**
- Canonical family: [redline](../redline/)
- Aliases: `@REDLINESUPPORT`, `Redline space-stripped (REDLINESUPPORT banner)`
- Variants observed: **1**
- CyStack observations represented: **1**

## What it targets / Mục tiêu thường gặp

| English | Tiếng Việt |
|---|---|
| Browser saved credentials, cookies, and autofill | Thông tin xác thực, cookie và dữ liệu tự động điền được lưu trong trình duyệt |
| Cryptocurrency wallet files and private keys | Tệp ví tiền điện tử và khóa riêng tư |
| System hardware, locale, timezone, and screen inventory | Thông tin phần cứng hệ thống, ngôn ngữ, múi giờ và cấu hình màn hình |
| Antivirus product inventory | Danh sách sản phẩm diệt virus |

## Detection notes / Ghi chú nhận diện

### English

Fingerprint requires three space-stripped substrings
together - `Name:TotalofRAM,` (the whitespace-stripped
canonical WMI Total-RAM dual-serialization, Redline-unique
and emitted in this space-free spelling by no other
cataloged format), `OperationSystem:` (the space-stripped
Redline OS typo - canonical Redline keeps the space intact),
and `FileLocation:` (Redline-canonical install-path key) -
with the `redline_market_bot` reseller marker absent.
Canonical Redline requires `Operation System:` with the
space and thereby declines this stripped variant; the
@SNATCH_CLOUD reseller variant gates on `redline_market_bot`
plus a `BuildID:` header this vanilla body lacks, so the
combination is unique across cataloged formats.

### Tiếng Việt

Dấu hiệu nhận diện yêu cầu ba chuỗi con đã bị loại bỏ khoảng trắng cùng xuất hiện - `Name:TotalofRAM,` (chuỗi serialization kép WMI Total-RAM chuẩn đã bị loại bỏ khoảng trắng, đặc trưng riêng của Redline và chỉ được tạo dữ liệu đầu ra theo cách viết không khoảng trắng này bởi duy nhất định dạng này trong danh mục), `OperationSystem:` (lỗi chính tả hệ điều hành của Redline đã bị loại bỏ khoảng trắng - Redline chuẩn vẫn giữ nguyên khoảng trắng), và `FileLocation:` (khóa đường dẫn cài đặt chuẩn của Redline) - trong khi không có dấu hiệu nhà bán lại `redline_market_bot`. Redline chuẩn yêu cầu `Operation System:` có khoảng trắng nên không khớp với biến thể bị loại bỏ khoảng trắng này; biến thể nhà bán lại @SNATCH_CLOUD dựa trên điều kiện `redline_market_bot` cùng tiêu đề `BuildID:` mà phần thân nguyên bản này không có, do đó tổ hợp này là duy nhất trong toàn bộ danh mục định dạng.

## Observed log variants

### `v_6324143d212e573afb8407eaa67ee94f`

- Format ID: `cs-redline-support-stripped-stealer`
- Observed filenames: `UserInformation.txt`
- Panel brand: -
- Distribution channel: `@REDLINESUPPORT`
- Attribution confidence: **high**
- Historical records represented: **1**
- Representative sample: [open sample](samples/v_6324143d212e573afb8407eaa67ee94f/UserInformation.txt)
- Sample SHA-256: `d7b3ac55d6de90d2df42d9250ad88bc0a2fafa131ae50d8a3290e34173e3d836`
- Sample provenance: CyStack Threat Intelligence collection, scrubbed for public research

Recognition anchors:

- Stable markers: -
- Field labels: `Anti-Viruses`, `AvailableKeyboardLayouts`, `Country`, `CurrentLanguage`, `FileLocation`, `Hardwares`, `HWID`, `IP`, `Location`, `Logdate`, `Name`, `OperationSystem`, `ProcessElevation`, `ScreenSize`, `Telegram`, `TimeZone`, `UAC`, `UserName`, `ZipCode`


## MITRE ATT&CK

| Technique | English | Tiếng Việt |
|---|---|---|
| [T1555](https://attack.mitre.org/techniques/T1555/) | Credentials from Password Stores | Thông tin xác thực từ kho mật khẩu |
| [T1555.003](https://attack.mitre.org/techniques/T1555/003/) | Credentials from Web Browsers | Thông tin xác thực từ trình duyệt web |
| [T1539](https://attack.mitre.org/techniques/T1539/) | Steal Web Session Cookie | Đánh cắp cookie phiên web |
| [T1005](https://attack.mitre.org/techniques/T1005/) | Data from Local System | Dữ liệu từ hệ thống cục bộ |
| [T1082](https://attack.mitre.org/techniques/T1082/) | System Information Discovery | Dò tìm thông tin hệ thống |

## Related catalog profiles

- [Redline](../redline/)

## Sources

- <https://flare.io/learn/resources/blog/redline-stealer-malware/>
- <https://go.recordedfuture.com/hubfs/reports/mtp-2021-1014.pdf>

Machine-readable record: [family.json](family.json)
