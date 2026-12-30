# Bán hàng — cách sử dụng

Công cụ bán hàng gọn nhẹ cho tạp hoá, quán cà phê và tiệm nhỏ: chạm hàng để lên đơn, thu tiền mặt hoặc hiện mã QR chuyển khoản, in hoặc chia sẻ phiếu, xem lại doanh thu theo ngày.

**Dùng ngay:** <https://congcubanhang.vercel.app/> (không cần đăng ký, không cần tài khoản)

Đây là một trong ba công cụ cùng một bộ, xem phần [Ba công cụ phối hợp thế nào](#ba-công-cụ-phối-hợp-thế-nào).

## Bắt đầu nhanh

1. **Mở đường dẫn trên** bằng điện thoại, máy tính bảng hoặc máy tính.
2. **Cài lên màn hình chính** để mở như một app thường:
   - Android (Chrome): menu ⋮ → *Cài đặt ứng dụng*.
   - iPhone (Safari): nút *Chia sẻ* → *Thêm vào MH chính*.
3. Vào tab **Cài đặt**, điền **Tên cửa hàng** rồi bấm **Lưu**. Chỉ tên là bắt buộc. Số điện thoại, địa chỉ và lời cảm ơn sẽ được in trên phiếu.
4. Vào tab **Hàng hoá** để thêm hàng, hoặc nhập sẵn danh sách từ file CSV (xem [Sao lưu và chuyển dữ liệu](#sao-lưu-và-chuyển-dữ-liệu)).
5. Quay lại tab **Bán hàng** và bắt đầu bán.

> Mọi dữ liệu nằm **trong trình duyệt của máy bạn đang dùng**, không gửi lên máy chủ nào. Vì vậy hãy sao lưu thường xuyên.
>
> Riêng lượt mở app được đếm ẩn danh bằng Vercel Web Analytics (không kèm hàng hoá, giá hay đơn). Muốn máy này không bị đếm: **Cài đặt → Giới thiệu → Không đếm máy này**.

## Cách dùng từng tab

### 🛒 Bán hàng

- Tìm hàng bằng ô *Tìm hàng…* hoặc chạm thẳng vào hàng trong danh sách. Chạm nhiều lần để tăng số lượng, hoặc chỉnh bằng nút + và − trong đơn.
- Món chưa có trong danh sách: bấm **＋ Hàng khác**, nhập giá bán rồi thêm vào đơn.
- Ô **Giảm giá** nhận số tiền (VD: `5000` hoặc `5k`) hoặc bấm nhanh các nút phần trăm.
- Thu tiền:
  - **💵 Thu đủ**: khách trả đủ tiền mặt, chốt đơn ngay.
  - **🏦 Chuyển khoản**: hiện mã QR để khách quét (cần khai ngân hàng ở Cài đặt).
  - **Thanh toán**: chọn tiền mặt hoặc chuyển khoản trước khi chốt.
- Sau khi chốt, bạn có thể **in** hoặc **chia sẻ phiếu** dưới dạng ảnh (gửi qua Zalo, email…).
- Hàng đánh dấu **Yêu thích** hiện lên đầu danh sách. Hàng đánh dấu **Hết hàng** hiện nhãn *Hết*.

### 📦 Hàng hoá

- **+ Thêm** để tạo hàng mới: tên, giá bán, đơn vị, nhóm. Cùng tên nhóm sẽ gom thành một nút lọc ở màn hình bán.
- Có thể đặt **giá khuyến mãi** (phải nhỏ hơn giá bán). Nếu bạn biết giá vốn và % lãi, nút **Tính giá bán** giúp tính nhanh.
- Chọn **Hết hàng** hoặc **Yêu thích** cho từng hàng. Chạm một hàng trong danh sách để sửa hoặc xoá.

### 📊 Đơn hàng

- Xem doanh thu và danh sách đơn theo **Hôm nay, 7 ngày, 30 ngày, Tháng này, Tất cả**, hoặc chọn một ngày hay một tháng cụ thể.
- Mục **Bán chạy** cho biết hàng nào bán nhiều nhất.
- Chạm vào một đơn để xem chi tiết và **xem phiếu** (in hoặc chia sẻ lại). Tại đây bạn cũng có thể đổi cách thanh toán (tiền mặt hay chuyển khoản) nếu chọn nhầm, hoặc **huỷ đơn** khi bán nhầm. Đơn huỷ vẫn được ghi lại, đánh dấu *đã huỷ* và có thể khôi phục.

### ⚙️ Cài đặt

- **Thông tin cửa hàng**: tên, loại tiệm (tạp hoá, quán cà phê hoặc khác; chỉ đổi cách hiển thị, không xoá dữ liệu), số điện thoại, địa chỉ, lời cảm ơn, tiền tố số phiếu, bước làm tròn giá.
- **Nhận chuyển khoản**: chọn ngân hàng, điền số tài khoản để hiện mã QR khi thanh toán và trên phiếu.
- **Giao diện và phản hồi**: màu nền sáng, tối hoặc theo máy; cỡ chữ và nút (vừa, lớn, rất lớn); rung, âm báo; giữ màn hình luôn sáng.
- **Dữ liệu**: sao lưu, khôi phục, nhập xuất CSV, trao đổi với app khác.

### Nhận chuyển khoản có nội dung sẵn (dùng với SePay)

Trong mục *Nhận chuyển khoản* có hai ô tuỳ chọn:

- **Gắn mã đơn vào nội dung chuyển khoản**: mỗi mã QR kèm sẵn mã đơn (gồm tiền tố số phiếu và số đơn 6 chữ số), giúp đối chiếu tiền về với từng đơn.
- **Thêm SEVQR vào đầu nội dung**: dành cho người dùng SePay, để giao dịch được định tuyến qua SePay.

Khi bật ô đầu tiên, tiền tố số phiếu chỉ nên gồm chữ không dấu, số và dấu gạch ngang (VD: `DH-`). Dưới ô có dòng ví dụ để bạn xem nội dung chuyển khoản sẽ ra sao.

## Sao lưu và chuyển dữ liệu

Vào **Cài đặt → Dữ liệu**:

| Việc cần làm | Nút |
| --- | --- |
| Sao lưu toàn bộ (hàng hoá, đơn, cài đặt) | ⬇ Sao lưu đầy đủ (JSON) |
| Khôi phục từ bản sao lưu hoặc sang máy mới | ⬆ Khôi phục từ JSON |
| Xuất hoặc nhập danh sách hàng để sửa bằng Excel | ⬇ Xuất hàng hoá (CSV) / ⬆ Nhập hàng hoá (CSV) |
| Xuất đơn để làm sổ sách | ⬇ Xuất đơn hàng (CSV) |
| Lấy file CSV mẫu | ⬇ Tải file CSV mẫu |

Trên điện thoại, nút Sao lưu cho bạn chọn nơi gửi file (Zalo, Drive, email…). Nếu đã hơn 7 ngày chưa sao lưu, app sẽ nhắc bạn. Khi nhập CSV, chọn **Gộp** để giữ dữ liệu hiện có, hoặc **Thay thế** để xoá phần cũ.

## Ba công cụ phối hợp thế nào

| Công cụ | Dùng để | Địa chỉ | Mã nguồn |
| --- | --- | --- | --- |
| **Đặt hàng** | Lên đơn đặt hàng nhà cung cấp, nhận hàng, đối chiếu giá nhập | <https://congcudathang.vercel.app/> | [congcudathang](https://github.com/quang06091988/congcudathang) |
| **Tính giá** | Từ giá nhập ra giá bán, theo dõi lãi, xem lại giá khi giá vốn đổi | <https://congcutinhgia.vercel.app/> | [congcutinhgia](https://github.com/quang06091988/congcutinhgia) |
| **Bán hàng** (công cụ này) | Bán tại quầy, thu tiền, in phiếu | <https://congcubanhang.vercel.app/> | [congcubanhang](https://github.com/quang06091988/congcubanhang) |

Ba app chạy độc lập, trên ba địa chỉ riêng. Chúng trao đổi dữ liệu bằng **gói trao đổi**, là một file nhỏ bạn gửi từ app này sang app kia (qua Zalo, Drive, email…). Trên đầu màn hình có nút mở nhanh app còn lại.

Luồng thường dùng: **Đặt hàng** → (gói giá nhập) → **Tính giá** → (gói giá bán) → **Bán hàng** → (gói hàng và báo cáo bán) → **Tính giá**.

Với **Bán hàng**, vào **Cài đặt → Dữ liệu → Trao đổi với app khác**:

- **⬇ Gửi cho Tính giá**: gửi danh sách hàng và báo cáo bán 30 ngày, để Tính giá biết hàng nào bán chạy và hàng nào hết.
- **⬆ Nhập gói từ app khác**: nhận gói giá bán, giá khuyến mãi, giá vốn do Tính giá xuất. App cho **xem trước** những gì sẽ thay đổi, và có nút **Hoàn tác** nếu nhập nhầm.
- Giá bán bạn sửa tay trong Bán hàng sẽ bị gói từ Tính giá ghi đè (có xem trước). Vì vậy nên để Tính giá là nơi quyết định giá.

## Mã nguồn mở

Toàn bộ mã nguồn nằm trong repo này và được phát hành theo giấy phép [MIT](LICENSE): bạn được dùng, sửa và chia sẻ lại, chỉ cần giữ lại thông tin tác giả.

- Cả app là **một file `index.html`**, không cần cài thêm gì, không có máy chủ. Dữ liệu lưu trong trình duyệt (localStorage).
- `sw.js` và `manifest.webmanifest` giúp app cài được lên màn hình chính và mở được khi mất mạng.
- Muốn tự chạy một bản riêng: tải repo về, mở `index.html`, hoặc đưa cả thư mục lên bất kỳ dịch vụ lưu trang tĩnh nào (repo này đang chạy trên Vercel).
- Thấy lỗi hoặc có ý tưởng: mở một *Issue* trên GitHub của repo.
