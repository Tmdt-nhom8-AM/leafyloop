# LeafyLoop – Website bán chậu ươm xơ dừa

Thư mục này là bản website hoàn chỉnh (một file `index.html` + thư mục `assets/img`).
Mở `index.html` bằng trình duyệt là chạy được ngay, không cần cài đặt gì.

## 1. Những gì đã thay đổi so với bản cũ

### a. Sửa lỗi tên sản phẩm ở trang chi tiết
- Trước đây, khi bấm vào "xem chi tiết" một bộ chậu, tiêu đề lớn (H1) lại là câu mô tả
  ("Thêm chỗ cho bầu cây", "Hai cỡ chậu, một góc vườn"…), không phải tên sản phẩm.
- Nay trang chi tiết hiển thị:
  - Tiêu đề H1 = **tên sản phẩm** ("Bộ 10 chậu nhỏ", "Bộ 10 chậu trung", "Bộ 20 hỗn hợp");
  - Nhãn nhỏ phía trên = cỡ + quy cách ("Ø12 · 10 chậu Ø12");
  - Tiêu đề phụ H2 = câu mô tả ngắn của bộ đó;
  - Tên trên thẻ trình duyệt (tab) = tên sản phẩm + "· LeafyLoop".

### b. Đơn hàng tự động ghi vào Google Form (khách không phải điền form)
- Khi khách bấm **"Xác nhận đặt hàng"**, website tự gửi một phản hồi vào Google Form
  của LeafyLoop, khách không phải mở hay điền form.
- Các trường được gửi tự động:

  | Câu hỏi trong Google Form | Giá trị website gửi |
  |---|---|
  | Họ và tên | Họ tên người nhận |
  | Số điện thoại | Số điện thoại người nhận |
  | Email (không bắt buộc) | Email nếu khách có nhập |
  | Sản phẩm | Tên bộ × số bộ = thành tiền; mã đơn; tạm tính; phí giao chờ xác nhận |
  | Địa chỉ chi tiết | Số nhà, đường + phường/xã + tỉnh/thành |
  | Ghi chú | Mã đơn, ngày đặt, ghi chú của khách |
  | Phương thức thanh toán | "Thanh toán khi nhận hàng" hoặc "Chuyển khoản" |

- Sau khi gửi, trang "Xác nhận đơn hàng" báo rõ đơn đã vào bảng tiếp nhận của LeafyLoop.
- Nếu mất mạng hoặc không gửi được, trang vẫn còn nút "Gửi đơn qua email" và hotline để dự phòng.
- Toàn bộ câu trả lời sẽ nằm trong trang **Câu trả lời (Responses)** của Google Form
  (và trong Google Sheet nếu bạn đã bấm "Liên kết với Trang tính").

- Cách đổi form khác (nếu sau này bạn tạo form mới): mở `index.html`, tìm dòng
  `var ORDER_FORM={` (khoảng cuối file) rồi thay URL và mã `entry.` tương ứng.

### c. Thêm ảnh vào website
- Ảnh chậu thật (đã cắt nền) thay cho hình vẽ SVG:
  - `chau-uom-nho.png` – chậu Ø10;
  - `chau-uom-lon.png` – chậu Ø12;
  - `combo-hai-chau.png` – cả hai cỡ.
  Ảnh dùng ở trang chủ (hero), thẻ sản phẩm, trang chi tiết, giỏ hàng và trang "Về LeafyLoop".
- Thêm các mục **thư viện ảnh** (bấm vào ảnh để xem lớn) ở cuối mỗi trang:
  - Trang chủ: ảnh chậu trên cỏ, so sánh hai cỡ;
  - Sản phẩm: ảnh danh mục ba bộ, thùng đóng hàng, bảng quy cách;
  - Từng trang chi tiết sản phẩm: ảnh chậu thật, ảnh thực tế, bảng thông số;
  - Hướng dẫn: thẻ 4 bước ươm;
  - Về LeafyLoop: logo banner, billboard, áo – nón – túi đồng phục;
  - Nhà vườn: thùng carton 200 chậu Ø12 (51 × 39 × 34 cm);
  - Thử nghiệm & dữ liệu: bảng quy cách;
  - Xác nhận đơn hàng: thẻ cảm ơn (Thank you card).

### d. Ảnh chưa đưa lên website (bạn quyết định giúp)
- `ảnh bảng giá đề xuất cho npp.png` – có **giá nhập cho nhà phân phối** (31.000đ/bộ Ø10…),
  đăng công khai sẽ lộ giá nhập. Nếu muốn, tôi chỉ đưa vào trang "Hợp tác" (cần đặt mật khẩu riêng).
- `ảnh chiết khấu và dk thanh toán.png` – lộ trình chiết khấu đại lý theo năm: tài liệu nội bộ/NPP.
- `ảnh bảng màu thương hiệu.png`, `ảnh biểu tượng sp.png` – tài liệu thiết kế nội bộ.
- `ảnh danh thiếp.png`, `ảnh cách đặt hàng.png` – trên ảnh ghi địa chỉ **"Xã Vĩnh Lộc, TP. HCM"**,
  trong khi website đang ghi **"Xã Thạnh Lộc, TP.HCM"**. Bạn xác nhận giúp địa chỉ nào đúng,
  tôi sẽ đồng bộ lại cả website lẫn ảnh rồi đăng lên trang Liên hệ.

## 2. Cách đưa website lên mạng
- Kéo toàn bộ thư mục `LeafyLoop-Website` (gồm `index.html` và `assets/`) lên hosting tĩnh
  bất kỳ: Vercel, Netlify, Cloudflare Pages, GitHub Pages…
- Nếu dùng Vercel: chọn "Add New → Project", kéo thả thư mục này, giữ nguyên cấu trúc.
- Lưu ý: phải đưa cả thư mục `assets/img` đi cùng, nếu thiếu thì ảnh sẽ không hiện.

## 3. Danh sách ảnh trong `assets/img` (16 ảnh, ~2,4 MB)
- `chau-uom-nho.png`, `chau-uom-lon.png`, `combo-hai-chau.png`
- `canh-dong-co-1.jpg`, `canh-dong-co-2.jpg`, `canh-dong-co-3.jpg`
- `huong-dan-4-buoc.jpg`, `danh-muc-san-pham.jpg`, `thong-so-san-pham.jpg`
- `thung-dung-san-pham.jpg`, `billboard.jpg`, `logo-banner.jpg`
- `ao-dong-phuc.jpg`, `non-dong-phuc.jpg`, `tui-vai.jpg`, `thankyoucard.jpg`

5 ảnh chưa đăng (`bang-gia-npp.jpg`, `chiet-khau-thanh-toan.jpg`, `danh-thiep.jpg`,
`cach-dat-hang.jpg`, `logo-leafyloop.jpg`) được để riêng ở thư mục
`C:\Users\Kha\Downloads\LeafyLoop-Ảnh-chưa-đăng` – không nằm trong thư mục website
để tránh bị truy cập công khai khi đưa lên mạng.
