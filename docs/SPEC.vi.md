# Đặc tả PKGBUILD của Lotus Linux

**Trạng thái: đã đóng băng (frozen) cho v1.0.** Đây là định dạng PKGBUILD
duy nhất mà lpm hiểu được. Không có cú pháp cũ (legacy), không có parser
dự phòng, và không có đường di trú (migration) nào bên trong lpm — một
PKGBUILD không theo đúng đặc tả này sẽ không parse được, chấm hết.

> **Lưu ý về việc kiểm tra (enforcement):** parser của lpm hiện tại chỉ
> kiểm tra `pkgname` và `pkgver` có rỗng hay không. Các quy tắc về ký
> tự/định dạng ở §2.1–§2.3 (tên chỉ viết thường, không có tiền tố `v` ở
> version, v.v.) là quy ước mà đặc tả này **yêu cầu** mọi packager phải
> tuân theo — nhưng parser **chưa** từ chối chúng ngay tại thời điểm
> parse. Hãy coi đây là quy tắc bắt buộc cho bất cứ thứ gì được merge vào
> repo; việc thêm kiểm tra thật sự ở tầng parser được liệt kê là việc
> "mềm/tương lai" ở §6.

---

## 1. Quy tắc cấp file

- PKGBUILD là một bash script. lpm parse nó bằng một parser C nhanh
  (native) trước; bash chỉ thực sự được **thực thi** cho
  `build()`/`check()`/`package()`, và làm parser dự phòng nếu parser
  nhanh không hiểu được file.
- **Cách viết dấu cách quanh `=`**: viết `key = "value"` (có dấu cách
  trước và sau `=`) là kiểu viết chuẩn (canonical) của Lotus. Kiểu
  `key="value"` (không dấu cách, kiểu Arch) parser vẫn chấp nhận, nhưng
  đó không phải là kiểu được tài liệu hóa/chuẩn — đừng dùng nó trong ví
  dụ hay template.
- **Comment**: dùng `#` đến hết dòng, giống bash.
- **Mở rộng biến (expansion)**: `${pkgver}` và `${pkgname}` có thể dùng
  bên trong giá trị chuỗi (cả scalar lẫn phần tử mảng) và được mở rộng
  dựa trên giá trị đã được gán *trước đó* trong cùng file. Tham chiếu
  "tới trước" (dùng biến trước khi nó được gán) sẽ không hoạt động.
- Thứ tự các trường trong file không quan trọng với parser, ngoại trừ
  việc một biến phải được gán trước khi thứ khác dùng `${...}` để mở
  rộng nó.

---

## 2. Các trường vô hướng (scalar)

| Trường | Bắt buộc | Kiểu | Quy tắc |
|---|---|---|---|
| `pkgname` | **có** | chuỗi | Tên gói. Xem §2.1 để biết quy tắc ký tự chính xác. Dùng để suy ra tên file của chính PKGBUILD (`pkgbuild_<pkgname>`) và tên file gói đã build. |
| `pkgver` | **có** | chuỗi | Chuỗi version từ upstream. Xem §2.2 để biết quy tắc định dạng chính xác. |
| `pkgrel` | **có** | chuỗi | Số revision đóng gói (packaging revision) của Lotus. Xem §2.3. Tăng số này, không phải `pkgver`, khi bạn sửa chính PKGBUILD mà upstream chưa ra bản mới. |
| `pkgdesc` | nên có | chuỗi | Mô tả một dòng, dễ đọc cho con người. Theo quy ước thì không có dấu chấm cuối câu. |
| `license` | nên có | chuỗi | Mã định danh SPDX hoặc tên ngắn (`MIT`, `GPL-3.0-only`, `Apache-2.0`). Một giá trị duy nhất — nếu gói có nhiều license, chọn cái chính/ràng buộc nhất và ghi chú phần còn lại trong `pkgdesc` hoặc comment. |
| `pkgtype` | không | chuỗi | `"source"` (mặc định) hoặc `"binary"`. Bất kỳ giá trị nào khác đều được xử lý như `"source"`. Quyết định lpm sẽ chạy `build()`/`package()` hay tải sẵn một `.lpkg` đã build. |

### 2.1 `pkgname` — quy tắc ký tự chính xác

**Quan trọng, và rất dễ bỏ sót: bộ giải quyết phụ thuộc (dependency
resolver) của lpm so khớp tên bằng `strcmp()` thuần túy, phân biệt hoa
thường (`dep.c`) — không có cơ chế dự phòng không phân biệt hoa thường ở
bất kỳ đâu trong code.** `"Python3"` và `"python3"` là hai tên gói hoàn
toàn không liên quan gì đến nhau đối với lpm. Viết sai hoa/thường không
tạo ra cảnh báo — nó tạo ra một dependency **âm thầm không bao giờ được
giải quyết**. Đây là lý do vì sao "chỉ viết thường" không chỉ là sở thích
về phong cách — đó là cách duy nhất để đảm bảo hai packager khác nhau,
hoặc cùng một packager sau sáu tháng, không vô tình tạo ra một xung đột
tên *trông giống* trùng lặp nhưng thực chất không phải vậy bên trong hệ
thống.

**Quy tắc:**
- Chỉ chữ cái ASCII viết thường (`a`–`z`), chữ số (`0`–`9`), gạch ngang
  (`-`), và gạch dưới (`_`).
- Phải bắt đầu bằng chữ cái viết thường hoặc chữ số — không được bắt đầu
  bằng `-` hay `_`.
- Không chữ hoa, không dấu cách, không ký tự Unicode, và không được có
  bất kỳ ký tự nào trong số:
  `$ % ^ & * ( ) + = { } [ ] | \ : ; " ' < > , . ? / ~ \` !`

| Sai | Đúng | Vì sao |
|---|---|---|
| `BusyBox` | `busybox` | Chữ hoa — sẽ âm thầm không khớp với `depends = ("busybox")` do người khác viết. |
| `Python3` | `python3` | Cùng lý do — chữ số thì được, nhưng chữ hoa thì không. |
| `my package` | `my-package` | Không dấu cách; dùng `-` hoặc `_` để ngăn cách từ. |
| `lib++` | `libxx` hoặc `lib-plusplus` | Không ký tự đặc biệt. |
| `-foo` | `foo` | Không được bắt đầu bằng ký tự ngăn cách. |

### 2.2 `pkgver` — quy tắc định dạng chính xác

`pkgver` được so sánh bằng hàm `version_compare()` của lpm (`util.c`),
hàm này tách chuỗi thành các đoạn số/chữ xen kẽ theo ranh giới `.` và `-`
rồi so sánh từng đoạn một. Một ký tự tiền tố không thuộc cấu trúc đoạn đó
— phổ biến nhất là chữ `v`/`V` mà ai đó copy thẳng từ tag trên GitHub —
sẽ làm lệch phép so sánh ngay từ đoạn đầu tiên, so một đoạn chữ với một
đoạn lẽ ra phải là số. Quy tắc an toàn là: **`pkgver` chính xác là số
version từ upstream, không hơn không kém.**

**Quy tắc:**
- Chỉ chữ số, chữ cái, `.`, và `-`, theo dạng đọc được như một version
  (ví dụ: `1.2.2`, `2024.06`, `1.2.2-beta`).
- **Không có tiền tố `v`/`V`.** Nếu upstream gắn tag release là `v1.2.2`,
  thì `pkgver` phải là `1.2.2` — tự bỏ nó đi khi viết PKGBUILD.
- Không có khoảng trắng ở đầu hoặc cuối.
- **Epoch được hỗ trợ**, ở dạng `epoch:version` (ví dụ: `2:1.2.2`) —
  `version_compare()` parse rõ ràng mọi thứ trước dấu `:` như một epoch
  dạng số, được so sánh trước phần còn lại của version. Chỉ dùng cái này
  cho trường hợp hiếm khi cách đánh version của upstream thay đổi theo
  cách phá vỡ thứ tự thông thường (ví dụ: đổi từ đánh số theo ngày sang
  semver và cách mới lại xếp thấp hơn) — không dùng mặc định.

| Sai | Đúng | Vì sao |
|---|---|---|
| `v1.2.2` | `1.2.2` | `v` phá vỡ phép so sánh từng đoạn với bất kỳ version nào không có nó. |
| `V1.2.2` | `1.2.2` | Tương tự, dù viết hoa hay không. |
| `1.2.2 ` | `1.2.2` | Khoảng trắng ở cuối trở thành một phần của đoạn cuối cùng. |
| `release-1.2.2` | `1.2.2` | Chỉ số version thôi — thông tin đóng gói thuộc về `pkgrel`, không phải `pkgver`. |

### 2.3 `pkgrel` — quy tắc định dạng chính xác

- Một số nguyên dương, viết dưới dạng chuỗi: `"1"`, `"2"`, `"3"`, ...
- Không số thập phân, không chữ cái, không số 0 ở đầu.
- Bắt đầu từ `"1"` cho lần đóng gói đầu tiên của một `pkgver` nhất định.
  Tăng số này khi bạn thay đổi chính PKGBUILD (một patch, một cờ build,
  sửa lại checksum) mà upstream chưa ra bản mới; đặt lại về `"1"` khi
  `pkgver` thay đổi.

| Sai | Đúng |
|---|---|
| `"1.1"` | `"1"`, rồi `"2"` cho revision kế tiếp |
| `"r1"` | `"1"` |
| `"01"` | `"1"` |

---

## 3. Các mảng dependency & metadata

Tất cả đều là mảng bash. **Bỏ qua mảng nào bạn không cần** — một mảng
không khai báo tương đương hoàn toàn với một mảng rỗng; không cần viết
`depends = ()` cho một gói không có dependency nào.

| Trường | Định dạng phần tử | Ý nghĩa |
|---|---|---|
| `depends` | `"name"` hoặc `"name>=ver"` / `"name<=ver"` / `"name=ver"` | Dependency lúc runtime. Toán tử version là tùy chọn; tên trơn nghĩa là "bất kỳ version nào, miễn có cài." |
| `makedepends` | `"name"` | Dependency chỉ cần lúc build. Không bắt buộc lúc runtime; không được ghi lại vào gói đã cài. |
| `recommends` | `"name"` | Dependency mềm — được đề xuất lúc cài, không bao giờ ép cài, không bao giờ chặn việc cài nếu thiếu. |
| `conflicts` | `"name"` | Các gói không thể cài cùng lúc với gói này. |
| `replaces` | `"name"` | (Các) tên gói cũ mà gói này thay thế (hỗ trợ đổi tên gói) — khi cài gói này, (các) tên được liệt kê được coi là đã thỏa mãn/đã bị thay thế. |
| `groups` | `"name"` | Nhãn nhóm tùy ý (ví dụ: `"xlib"`) dùng cho thao tác hàng loạt, không dùng để giải quyết dependency. |
| `backup` | `"đường/dẫn/tương-đối"` | Đường dẫn file cấu hình, tương đối với thư mục gốc cài đặt, sẽ được giữ nguyên qua các lần nâng cấp/cài lại thay vì bị ghi đè âm thầm. |

Giới hạn thực tế (được parser áp đặt, thường không đáng để chạm tới): tối
đa 128 phần tử cho `depends`/`makedepends`/`recommends`/`conflicts`/
`replaces`/`groups`, tối đa 64 cho `backup`.

Cách parse toán tử version (`dep_satisfied()`): `>=`, `<=`, và `=` là
những toán tử duy nhất được hỗ trợ. `>` và `<` (nghiêm ngặt) hiện **không**
được hỗ trợ — dùng `>=`/`<=` ngay cả khi ý bạn là nghiêm ngặt, hoặc bỏ
toán tử nếu version nào được cài cũng chấp nhận được.

---

## 4. `sources` / `checksums` — phần cốt lõi của đặc tả này

Đây là phần thay thế các trường scalar kiểu Arch cũ, và là phần quan
trọng nhất cần viết đúng.

```bash
sources = (
    "https://example.org/foo-${pkgver}.tar.xz"
    "patches/musl-fix.patch"
)

checksums = (
    "sha512:aabbcc...."
    "SKIP"
)
```

**Quy tắc:**

- `sources` là một mảng bash. Mỗi phần tử là một URL đầy đủ (được tải qua
  mạng) hoặc một đường dẫn tương đối so với thư mục chứa PKGBUILD (dùng
  nguyên trạng, thường là file patch đi kèm gói). Parser không bao giờ
  viết lại, diễn giải lại, hay di chuyển các chuỗi này — bạn viết gì thì
  downloader nhận đúng như vậy.
- `checksums` là mảng **ghép theo vị trí (positionally paired)**:
  `checksums[i]` mô tả `sources[i]`, cùng chỉ số, không ngoại lệ. Nếu bạn
  thêm một source vào giữa mảng, checksum của nó phải được chèn vào đúng
  vị trí đó — thêm vào cuối sẽ âm thầm ghép nó với sai source.
- Mỗi phần tử `checksums` là một trong số:
  - `"sha512:<128 ký tự hex>"` — xác minh bằng SHA-512
  - `"sha256:<64 ký tự hex>"` — xác minh bằng SHA-256
  - `"md5:<32 ký tự hex>"` — xác minh bằng MD5 (chỉ dùng cho source cũ từ
    upstream; ưu tiên sha256/sha512 cho bất kỳ thứ gì bạn tự kiểm soát)
  - `"SKIP"` — không xác minh, một cách tường minh. Phù hợp cho file
    patch bạn tự viết và có thể tự đọc-kiểm tra; **không** phù hợp cho
    tarball từ upstream.
- Thuật toán được đọc **hoàn toàn từ tiền tố** — không có trường riêng
  cho từng thuật toán, và không có tự động nhận diện theo độ dài hash.
  Viết đúng tiền tố, nếu không phần tử đó sẽ không xác minh được gì cả.
- Một phần tử `checksums` bị thiếu (ít checksum hơn số source) được xử
  lý như chưa xác minh cho source đó, kèm cảnh báo — không phải lỗi
  cứng. Đừng dựa vào điều này; nó tồn tại để tránh làm hỏng build vì một
  sơ suất của tác giả, không phải như một cách cố ý để bỏ qua xác minh
  một cách âm thầm.
- **Chỉ khoảng trắng là đủ để ngăn cách các phần tử mảng.** Dạng nhiều
  dòng (mỗi dòng một phần tử, cho phép dòng trống) và dạng một dòng
  `sources = ("a" "b")` đều hợp lệ. Dấu chấm phẩy hoặc dấu phẩy giữa các
  phần tử được chấp nhận nhưng không bao giờ là bắt buộc — đừng viết
  tooling hay tài liệu giả định rằng cần một trong hai.
- Tối đa 32 phần tử cho mỗi mảng `sources`/`checksums`.

**Đã bị loại bỏ hoàn toàn, không bao giờ quay lại:** `source`, `source2`,
`source3`, `sha256sums`, `sha512sums`, `md5sums`. Một PKGBUILD dùng bất
kỳ trường nào trong số này sẽ có số source/checksum bằng 0 đối với lpm —
đây không phải là cảnh báo, mà là một kết quả rỗng âm thầm, vì vậy đừng
để sót file nào còn dùng nửa cũ nửa mới.

---

## 5. Các hàm build

| Hàm | Bắt buộc | Chạy với quyền | Mục đích |
|---|---|---|---|
| `build()` | không | không có quyền root, trong `$srcdir` | Biên dịch. Bỏ qua cho các gói không cần bước build (ví dụ: gói script/dữ liệu thuần túy). |
| `check()` | không | không có quyền root | Bộ test. Chỉ chạy nếu `--strict`/cấu hình yêu cầu test fail là lỗi nghiêm trọng, hoặc được yêu cầu tường minh; nếu không thì chỉ mang tính thông tin. |
| `package()` | **có** | không có quyền root, ghi vào `$pkgdir` | Dàn dựng cây cài đặt cuối cùng. Đây là hàm duy nhất lpm thực sự yêu cầu — mọi thứ được cài đặt đều đến từ những gì nằm trong `$pkgdir` sau hàm này. |

Có sẵn bên trong các hàm này: `$srcdir` (source đã giải nén), `$pkgdir`
(thư mục gốc để dàn dựng — cài vào đây theo kiểu gọi lệnh
`DESTDIR="$pkgdir"`), và `${pkgname}`/`${pkgver}`/`${pkgrel}`.

**`uninstall()` không được hỗ trợ.** lpm có phát hiện hàm này có tồn tại
hay không (để chẩn đoán/phát hiện định dạng cũ) nhưng **sẽ không bao giờ
gọi nó**. Toàn bộ việc gỡ cài đặt do lpm tự xử lý thông qua danh sách
file đã ghi lại. Đừng viết hàm này với kỳ vọng nó sẽ chạy — hãy dùng hook
(một cơ chế riêng, nằm ngoài đặc tả này) nếu bạn cần hành vi lúc gỡ cài.

---

## 6. Cái gì đã đóng băng, cái gì có thể còn thay đổi

**Đã đóng băng — sẽ không thay đổi nếu không tăng phiên bản đặc tả lớn:**
- Cách ghép theo vị trí của `sources`/`checksums` và cách chọn thuật toán
  qua tiền tố
- Chỉ một cú pháp duy nhất; không bao giờ nhận diện lại tên trường cũ
- `package()` là hàm duy nhất bắt buộc; `uninstall()` không bao giờ được
  thực thi
- Các tiền tố checksum: `sha512:` / `sha256:` / `md5:` / `SKIP`

**Mềm — có thể thay đổi trong một bản cập nhật đặc tả nhỏ:**
- Tập giá trị `pkgtype` được công nhận chính xác
- Ý nghĩa của `groups` ngoài "nhãn cho thao tác hàng loạt"
- Cơ chế hook cho pre/post install/remove (chưa nằm trong tài liệu này)
- Việc có thêm toán tử version nghiêm ngặt (`>`, `<`) vào dependency spec
  hay không
- Việc kiểm tra ở tầng parser cho các quy tắc tên/định dạng ở §2.1–§2.3
  (hiện tại chỉ là quy ước trong đặc tả, chưa bị từ chối lúc parse — xem
  lưu ý ở đầu tài liệu này)

Nếu một trong hai danh sách trên thay đổi, số phiên bản của tài liệu này
(bên dưới) sẽ được tăng lên và thay đổi đó được ghi lại trong
`CHANGELOG.md` giống như bất kỳ thay đổi phá vỡ tương thích nào khác của
lpm.

---

**Phiên bản đặc tả:** 1 (khớp với định dạng `sources=()`/`checksums=()`
của lpm 1.5.0)
