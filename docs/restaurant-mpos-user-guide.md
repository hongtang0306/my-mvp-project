# Restaurant mPOS – Hướng dẫn sử dụng

Tài liệu dành cho **nhân viên phục vụ, thu ngân và quản lý nhà hàng**. Hướng dẫn theo đúng phiên bản hiện tại của ứng dụng.

---

## 1. Trước khi bắt đầu

- Mở ứng dụng bằng trình duyệt (Chrome, Edge…) trên máy tính hoặc máy tính bảng.
- Ứng dụng **không cần đăng nhập**. Ai mở cũng dùng được mọi chức năng.
- ⚠️ **Dữ liệu chỉ lưu trên trình duyệt của máy đang dùng.**
  - Mở trên máy khác, hoặc trình duyệt khác, sẽ **không** thấy dữ liệu của máy này.
  - **Không** xoá lịch sử/dữ liệu trình duyệt và **không** dùng chế độ ẩn danh, nếu không sẽ mất toàn bộ bàn, order, khách hàng và báo cáo.
- Thanh menu bên trái có các mục:

| Mục | Dùng để | Ai dùng |
|---|---|---|
| Quản lý bàn | Xem sơ đồ bàn, đặt bàn, gọi món, chuyển bàn, thanh toán | Phục vụ, Thu ngân |
| Cấu hình bàn ăn | Thêm/sửa/xoá bàn, tầng, loại bàn | Quản lý |
| Quản lý Menu | Thêm/sửa/xoá món, bật/tắt món | Quản lý |
| Lịch sử khách hàng | Tra cứu khách và các lần thanh toán | Quản lý |
| Báo cáo tổng hợp | Doanh thu, món bán chạy, thống kê | Quản lý |

---

## 2. Ý nghĩa màu và trạng thái bàn

| Màu ô bàn | Trạng thái | Ý nghĩa | Bấm vào bàn sẽ mở |
|---|---|---|---|
| ⬜ Trắng | **Trống sạch** | Sẵn sàng đón khách | Form đặt bàn |
| 🟨 Vàng | **Đã đặt** | Đã có khách đặt, chưa tới | Chi tiết bàn |
| 🟦 Xanh dương | **Đang phục vụ** | Khách đang ngồi | Chi tiết bàn |
| 🟥 Đỏ | **Bàn dơ** | Khách đã về, cần dọn | Chi tiết bàn |
| 🟧 Cam | **Bảo trì** | Bàn hỏng / đang sửa | Đổi trạng thái |
| ⬛ Xám | **Tạm ngưng** | Tạm không dùng | Đổi trạng thái |

**Vòng đời chuẩn của một bàn:**

```
Trống sạch → Đã đặt → Đang phục vụ → (Thanh toán) → Bàn dơ → (Dọn bàn) → Trống sạch
```

Khách vãng lai không đặt trước cũng đi theo vòng này: tạo đặt bàn ngay khi khách tới (mục 4.1), rồi gọi món (mục 5).

---

## 3. Màn hình Quản lý bàn

1. Bấm **Quản lý bàn** ở menu trái.
2. Bàn được hiển thị theo từng tầng. Mỗi ô ghi mã bàn (VD `T1-01`), số chỗ, loại bàn và trạng thái.
3. **Lọc bàn:**
   - Chọn **Tầng** hoặc **Loại bàn** ở mục *Bộ lọc*.
   - Bấm vào một ô màu ở mục *Chú thích* để chỉ xem bàn ở trạng thái đó. Bấm lại để bỏ lọc.
4. Tab **Lịch sử chuyển bàn** xem tất cả các lần chuyển bàn.

---

## 4. Đặt bàn

### 4.1 Tạo đặt bàn
1. Bấm vào một bàn **Trống sạch** (màu trắng).
2. Nhập thông tin:
   - **Tên khách hàng** – bắt buộc
   - **Số điện thoại** – bắt buộc, đúng **10 chữ số**
   - **Thời gian đặt bàn** – bắt buộc
   - **Số lượng khách**
   - **Ghi chú đặc biệt** – tuỳ chọn (VD: "Tiệc sinh nhật")
3. Bấm **Xác nhận đặt bàn**. Bàn chuyển sang màu vàng **Đã đặt**.

> 💡 Nên nhập đúng số điện thoại: hệ thống dùng SĐT để nhận ra khách quen và cộng dồn lịch sử chi tiêu.
> ⚠️ Hệ thống **không** kiểm tra trùng giờ đặt, cũng **không** kiểm tra số khách so với số chỗ của bàn. Bạn cần tự kiểm tra.

### 4.2 Khách tới nhận bàn
Có 2 cách:
- **Gọi món luôn** (mục 5): khi lưu order đầu tiên, bàn tự chuyển sang **Đang phục vụ**.
- Hoặc trong chi tiết bàn → **Cập nhật trạng thái** → chọn **Đang phục vụ**.

### 4.3 Huỷ đặt bàn
Mở bàn → **Cập nhật trạng thái** → chọn **Trống sạch** → xác nhận. Thông tin đặt bàn sẽ bị xoá.

> ⚠️ Bàn đã đặt **không tự huỷ** khi khách không tới. Cuối ca, hãy rà các bàn màu vàng và huỷ thủ công những bàn quá giờ.

---

## 5. Gọi món / thêm món

1. Bấm vào bàn **Đã đặt** hoặc **Đang phục vụ** để mở chi tiết bàn.
2. Ở phần gọi món:
   - Gõ tên món vào ô **Tìm món...** hoặc chọn danh mục để lọc.
   - Bấm **+ / −** để tăng/giảm số lượng từng món. Phần *Món đã chọn* hiển thị **Tổng hiện tại** và **Tổng mới**.
3. Bấm **Xác nhận**, rồi xác nhận thêm lần nữa để lưu.
4. **Bỏ một món:** giảm số lượng về 0 rồi **Xác nhận**.
5. Bấm **Hủy** nếu muốn bỏ các thay đổi chưa lưu.

> 💡 Chỉ những món đang **Có sẵn** mới hiện trong danh sách gọi món.
> ⚠️ Không gọi món cho bàn **Bàn dơ**. Hệ thống vẫn cho lưu nhưng bàn không đổi trạng thái, rất dễ nhầm.

---

## 6. Chuyển bàn

Dùng khi khách muốn đổi chỗ, ghép bàn…

1. Mở chi tiết bàn **Đang phục vụ** → bấm **Chuyển bàn**. Nút này chỉ bật khi bàn đang phục vụ.
2. Chọn **bàn đích**. Danh sách chỉ hiện các bàn **Trống sạch** và có **số chỗ ≥ bàn hiện tại**.
3. Nhập **lý do** (bắt buộc), VD: "Khách hàng yêu cầu".
4. Bấm **Xác nhận chuyển bàn**.

**Kết quả:**
- Bàn mới nhận toàn bộ thông tin khách và món đã gọi, trạng thái **Đang phục vụ**.
- Bàn cũ chuyển sang **Bàn dơ**, chờ dọn.

Xem lại: nút **Lịch sử chuyển bàn** trong chi tiết bàn, hoặc tab **Lịch sử chuyển bàn** ở màn Quản lý bàn.

---

## 7. Thanh toán

1. Mở chi tiết bàn → bấm **Thanh toán** → xác nhận. Nút chỉ bật khi bàn có ít nhất 1 món.
2. Kiểm tra danh sách món, **Tạm tính**, **VAT (10%)** và **Tổng cộng**.
3. Chọn **Phương thức thanh toán**: **Tiền mặt**, **Thẻ** hoặc **QR Code**.
4. Bấm **Xác nhận thanh toán** và chờ khoảng 1–2 giây ("Đang xử lý...").
5. Thông báo "Thanh toán thành công!" hiện ra. Bàn chuyển sang **Bàn dơ** (màu đỏ).

> ⚠️ Ứng dụng **chỉ ghi nhận** thanh toán, **không** kết nối máy POS, ngân hàng hay ví điện tử. Hãy thu tiền / quẹt thẻ / kiểm tra chuyển khoản QR **trước**, rồi mới bấm Xác nhận.
> ⚠️ Không có chức năng huỷ thanh toán hay hoàn tiền, cũng chưa có giảm giá. Kiểm tra kỹ trước khi xác nhận.
> 💡 Bàn không có thông tin đặt bàn sẽ được ghi nhận là "Khách lẻ".

---

## 8. Dọn bàn và đổi trạng thái bàn

### 8.1 Dọn bàn
Sau khi dọn xong: mở bàn **Bàn dơ** → **Cập nhật trạng thái** → chọn **Trống sạch**.

### 8.2 Bảo trì / Tạm ngưng
- **Đưa vào bảo trì / tạm ngưng:** mở bàn → **Cập nhật trạng thái** → chọn **Bảo trì** hoặc **Tạm ngưng**.
- **Mở lại:** bấm vào bàn màu cam/xám → chọn **Trống sạch** → xác nhận.

### 8.3 Các thao tác KHÔNG nên làm

Hệ thống hiện chưa chặn hết các thao tác sau, nên mọi người cần tự tránh:

| Không nên | Vì sao |
|---|---|
| Đổi bàn **Đang phục vụ** sang **Trống sạch** | **Mất toàn bộ món chưa thanh toán** |
| Đưa bàn **còn khách / còn món** vào Bảo trì hoặc Tạm ngưng | Khi mở lại, các món chưa thanh toán sẽ bị xoá |
| Đổi trạng thái bàn ở màn **Cấu hình bàn ăn** trong giờ phục vụ | Màn này không kiểm tra gì và không xoá dữ liệu cũ, nên bàn "trống" vẫn còn order của khách trước |

> Muốn đưa bàn đang có khách sang trạng thái khác: hãy **thanh toán** hoặc **chuyển bàn** trước.

---

## 9. Cấu hình bàn ăn (Quản lý)

Bấm **Cấu hình bàn ăn**. Màn này có 3 tab.

### 9.1 Tab Quản lý tầng
- **Thêm tầng mới:** nhập Tên tầng, Mô tả, **Số bàn tối đa** trên tầng.
- **Sửa / Xóa:** chỉ xoá được tầng **không còn bàn**.

### 9.2 Tab Quản lý danh mục (loại bàn)
- **Thêm danh mục mới:** nhập Tên (VD: VIP, Thường), Mô tả, Màu sắc.
- **Sửa / Xóa:** chỉ xoá được loại bàn **không còn bàn nào dùng**.

### 9.3 Tab Quản lý bàn
- **Thêm bàn mới:** nhập Mã bàn, Số ghế, Tầng, Danh mục. Bàn mới ở trạng thái **Trống sạch**.
  - Không thêm được nếu tầng đã đủ *Số bàn tối đa*.
  - Hệ thống **không** kiểm tra trùng mã bàn. Hãy đặt mã không trùng, VD `T1-05`.
- **Sửa:** đổi mã, số ghế, tầng, danh mục.
- **Xóa:** chỉ xoá được bàn **Trống sạch**.
- Lọc danh sách theo tầng, trạng thái, danh mục; bấm tiêu đề cột để sắp xếp.

---

## 10. Quản lý Menu (Quản lý)

Bấm **Quản lý Menu**. Đầu trang có các số liệu: *Tổng số món*, *Món có sẵn*, *Ngừng phục vụ*.

| Việc cần làm | Cách làm |
|---|---|
| **Thêm món** | Bấm **+ Tạo món mới** → nhập Tên, Giá (> 0), Danh mục, Mô tả, 1 hình ảnh → lưu |
| **Sửa món** | Bấm **Sửa** ở dòng món → chỉnh thông tin → lưu |
| **Tạm hết món** | **Sửa** → chọn **Ngừng phục vụ**. Món sẽ ẩn khỏi màn gọi món. Chọn **Có sẵn** để bán lại |
| **Xóa món** | Bấm **Xóa** → xác nhận. Không xoá được món đang có trong order của bàn nào đó |
| **Tìm / lọc** | Ô *Tìm kiếm món ăn*, lọc theo *Danh mục* và *Trạng thái*; bấm tiêu đề cột để sắp xếp |

> 💡 Nên dùng ảnh dung lượng nhỏ. Ảnh được lưu ngay trong trình duyệt, ảnh lớn có thể làm đầy bộ nhớ.
> 💡 Đổi giá món không ảnh hưởng các hoá đơn đã thanh toán.
> Danh mục món hiện cố định 5 loại: Khai vị, Món chính, Lẩu, Đồ uống, Tráng miệng.

---

## 11. Lịch sử khách hàng (Quản lý)

Khách hàng được **tự động tạo khi thanh toán**, theo tên và SĐT trong thông tin đặt bàn. Không cần nhập tay.

- **Tab Danh sách khách hàng:**
  - Tìm theo tên, SĐT hoặc mã khách hàng (mã dạng `KH…`).
  - Lọc theo khoảng ngày, phương thức thanh toán, khoảng số tiền.
  - Chọn một khách để xem tổng chi tiêu, số lần đến, lần đầu/lần cuối đến, và danh sách các lần thanh toán. Bấm vào từng lần để xem chi tiết món.
- **Tab Thống kê:** tổng số khách, tổng doanh thu, giá trị trung bình mỗi lần thanh toán, top khách hàng.
- Nút **Tạo dữ liệu mẫu** chỉ dùng để chạy thử. **Không bấm khi đang vận hành thật**, vì sẽ thêm khách hàng giả vào dữ liệu.

---

## 12. Báo cáo tổng hợp (Quản lý)

1. Bấm **Báo cáo tổng hợp**.
2. Chọn khoảng thời gian.
3. Xem các tab: Tổng quan · Món ăn yêu thích · Khách hàng · Phương thức thanh toán · Doanh thu theo thời gian · Đơn hàng · Lợi nhuận · Doanh thu theo khu vực.

> ⚠️ **Lưu ý quan trọng:** hiện chỉ lựa chọn **"Tùy chọn..."** (nhập ngày từ – đến) là lọc đúng. Các lựa chọn *Hôm nay / Hôm qua / Tuần này / Tháng này* đang hiển thị **toàn bộ dữ liệu từ trước tới nay**.
> ⚠️ Tab **Lợi nhuận** chỉ là ước tính, tính chi phí cố định bằng 60% doanh thu.
> ⚠️ Báo cáo có kèm dữ liệu mẫu do hệ thống tự tạo. Chưa xuất được ra file.

---

## 13. Câu hỏi thường gặp

**Mở ứng dụng trên máy khác không thấy bàn/khách cũ?**
Dữ liệu chỉ nằm trên trình duyệt của máy đã nhập. Hãy dùng cố định một máy / một trình duyệt.

**Nút Thanh toán bị mờ, không bấm được?**
Bàn chưa có món nào. Hãy gọi món trước (mục 5).

**Nút Chuyển bàn bị mờ?**
Chỉ chuyển được bàn đang ở trạng thái **Đang phục vụ**.

**Không thấy bàn trống nào để chuyển sang?**
Bàn đích phải **Trống sạch** và có **số chỗ ≥ bàn hiện tại**. Hãy dọn bàn (mục 8.1) hoặc chọn bàn lớn hơn.

**Không đổi được bàn "Đang phục vụ" sang "Bàn dơ"?**
Bàn còn món chưa thanh toán. Hãy **Thanh toán** trước; sau khi thanh toán, bàn tự chuyển sang Bàn dơ.

**Món không hiện trong danh sách gọi món?**
Món đang ở trạng thái **Ngừng phục vụ**. Nhờ quản lý bật lại **Có sẵn** trong Quản lý Menu.

**Lỡ xoá nhầm món / bàn?**
Không khôi phục được. Hãy tạo lại.
