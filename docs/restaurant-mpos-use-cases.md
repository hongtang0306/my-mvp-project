# Restaurant mPOS – Bộ Use Case (AS-IS)

> Dựng lại từ code ở nhánh `main`, commit `7db9f4c`. Mã use case theo dạng `UC-<tính năng>.<thứ tự>`.
> Ứng dụng **chưa có đăng nhập/phân quyền**: mọi người dùng thấy đủ menu. Cột "Actor" là vai trò dự kiến về mặt nghiệp vụ, hệ thống chưa kiểm soát.
> Thông tin trong ngoặc vuông là nguồn: `[code]` đọc được từ code, `[giả định]` là suy luận và cần xác nhận lại.

## 0. Danh mục tính năng & use case

| Tính năng | Use case | Actor chính | Màn hình (route) |
|---|---|---|---|
| **F01 – Sơ đồ bàn** | UC-01.01 Xem sơ đồ bàn theo tầng | Phục vụ, Thu ngân | `/tables` |
| | UC-01.02 Lọc bàn theo tầng / loại bàn / trạng thái | Phục vụ, Thu ngân | `/tables` |
| | UC-01.03 Xem chi tiết bàn | Phục vụ, Thu ngân | `/tables` → modal chi tiết |
| **F02 – Đặt bàn** | UC-02.01 Đặt bàn | Phục vụ | `/tables` |
| | UC-02.02 Nhận khách (Đã đặt → Đang phục vụ) | Phục vụ | `/tables` |
| | UC-02.03 Huỷ đặt bàn | Phục vụ | `/tables` |
| **F03 – Gọi món** | UC-03.01 Gọi món / cập nhật order | Phục vụ | `/tables` → modal chi tiết |
| **F04 – Chuyển bàn** | UC-04.01 Chuyển bàn | Phục vụ | `/tables` → modal chi tiết |
| | UC-04.02 Xem lịch sử chuyển bàn | Phục vụ, Quản lý | `/tables` tab "Lịch sử chuyển bàn"; modal chi tiết |
| **F05 – Thanh toán** | UC-05.01 Thanh toán bàn | Thu ngân | `/tables` → modal chi tiết |
| **F06 – Trạng thái bàn** | UC-06.01 Đổi trạng thái bàn (vận hành) | Phục vụ, Quản lý | `/tables` |
| | UC-06.02 Dọn bàn (Bàn dơ → Trống sạch) | Phục vụ | `/tables` |
| **F07 – Cấu hình bàn** | UC-07.01 Quản lý bàn (thêm / sửa / xoá) | Quản lý | `/table-config` tab Bàn |
| | UC-07.02 Đổi trạng thái bàn (quản trị) | Quản lý | `/table-config` tab Bàn |
| | UC-07.03 Quản lý tầng | Quản lý | `/table-config` tab Tầng |
| | UC-07.04 Quản lý loại bàn | Quản lý | `/table-config` tab Danh mục |
| **F08 – Menu** | UC-08.01 Xem / tìm / lọc / sắp xếp menu | Quản lý | `/menu` |
| | UC-08.02 Thêm món | Quản lý | `/menu` |
| | UC-08.03 Sửa món (kể cả bật/tắt phục vụ) | Quản lý | `/menu` |
| | UC-08.04 Xoá món | Quản lý | `/menu` |
| **F09 – Khách hàng** | UC-09.01 Tìm kiếm khách hàng | Quản lý | `/customer-history` |
| | UC-09.02 Xem lịch sử order của khách | Quản lý | `/customer-history` |
| | UC-09.03 Xem thống kê khách hàng | Quản lý | `/customer-history` tab Thống kê |
| **F10 – Báo cáo** | UC-10.01 Xem báo cáo tổng hợp | Quản lý | `/comprehensive-report` |

**Chưa triển khai** `[code]`: `/` (Trang chủ chỉ có chữ), `/orders`, `/bookings`, `/payments`. Ba route sau chỉ là component rỗng và không có trên menu.

---

## F01 – Sơ đồ bàn

### UC-01.01 Xem sơ đồ bàn theo tầng
- **Actor:** Phục vụ, Thu ngân
- **Tiền điều kiện:** Không có.
- **Luồng chính:**
  1. Người dùng mở "Quản lý bàn".
  2. Hệ thống đọc `restaurant-tables`. Lần đầu chưa có dữ liệu thì nạp 12 bàn mẫu (3 tầng) và đồng bộ với cấu hình bàn.
  3. Hệ thống hiển thị bàn theo từng tầng. Mỗi ô bàn gồm mã bàn, số chỗ, loại bàn, trạng thái, và màu theo trạng thái (Trống sạch trắng, Đã đặt vàng, Đang phục vụ xanh dương, Bàn dơ đỏ, Bảo trì cam, Tạm ngưng xám).
- **Hậu điều kiện:** Không đổi dữ liệu.
- **Nguồn:** `TableManagement.tsx` `[code]`

### UC-01.02 Lọc bàn
- **Luồng chính:** Chọn tầng và/hoặc loại bàn trong dropdown; bấm vào ô chú thích trạng thái để lọc theo trạng thái (bấm lần nữa để bỏ lọc).
- **Nguồn:** `TableManagement.tsx` – `filteredTables` `[code]`

### UC-01.03 Xem chi tiết bàn
- **Actor:** Phục vụ, Thu ngân
- **Luồng chính:** Bấm vào một bàn. Hệ thống mở màn hình tuỳ theo trạng thái của bàn:

| Trạng thái bàn | Màn hình mở ra |
|---|---|
| Trống sạch | Form đặt bàn (UC-02.01) |
| Bảo trì, Tạm ngưng | Modal đổi trạng thái (UC-06.01) |
| Đã đặt, Đang phục vụ, Bàn dơ | Modal chi tiết: thông tin khách và booking, đổi trạng thái, nút Thanh toán, nút Chuyển bàn, lịch sử chuyển bàn của bàn, panel gọi món |

- **Nguồn:** `TableManagement.handleTableClick`, `TableDetailsModal.tsx` `[code]`

---

## F02 – Đặt bàn

### UC-02.01 Đặt bàn
- **Actor:** Phục vụ
- **Tiền điều kiện:** Bàn đang **Trống sạch**.
- **Luồng chính:**
  1. Bấm vào bàn trống để mở form đặt bàn.
  2. Nhập tên khách, SĐT, thời gian, số khách và ghi chú (không bắt buộc).
  3. Bấm xác nhận. Hệ thống gắn booking vào bàn và chuyển trạng thái sang **Đã đặt**, hiện toast "Đặt bàn thành công!".
- **Ngoại lệ:**
  - E1: thiếu tên, SĐT hoặc thời gian → báo lỗi tại trường.
  - E2: SĐT không đủ đúng 10 chữ số → báo "Số điện thoại không hợp lệ".
- **Quy tắc:**
  - Không kiểm tra số khách so với số chỗ của bàn.
  - Không kiểm tra trùng giờ đặt.
  - Booking không tự hết hạn. `[code]`
- **Nguồn:** `BookingModal.tsx`, `TableManagement.handleCreateBooking` `[code]`

### UC-02.02 Nhận khách
- **Actor:** Phục vụ
- **Tiền điều kiện:** Bàn **Đã đặt**.
- **Luồng chính (2 cách):**
  - (a) Đổi trạng thái thủ công sang **Đang phục vụ**.
  - (b) Gọi món lần đầu (UC-03.01): hệ thống tự chuyển Đã đặt → Đang phục vụ.
- **Hậu điều kiện:** Bàn **Đang phục vụ**; booking vẫn được giữ lại.
- **Nguồn:** `TableManagement.handleStatusChange`, `handleUpdateOrder` `[code]`

### UC-02.03 Huỷ đặt bàn
- **Actor:** Phục vụ
- **Luồng chính:** Đổi trạng thái bàn Đã đặt sang **Trống sạch**. Hệ thống xoá booking và order của bàn.
- **Ghi chú:** Không có nút "Huỷ đặt" riêng và không lưu lý do huỷ. `[code]`

---

## F03 – Gọi món

### UC-03.01 Gọi món / cập nhật order
- **Actor:** Phục vụ
- **Tiền điều kiện:** Đang mở modal chi tiết bàn.
- **Luồng chính:**
  1. Panel bên phải liệt kê các món đang **available**, có ô tìm kiếm và lọc danh mục.
  2. Tăng/giảm số lượng từng món; hệ thống hiển thị tạm tính.
  3. Bấm xác nhận rồi xác nhận lần 2. Hệ thống ghi đè toàn bộ `orderItems` của bàn.
  4. Nếu bàn đang Đã đặt thì tự chuyển sang Đang phục vụ.
- **Luồng thay thế:** Giảm số lượng về 0 rồi xác nhận sẽ bỏ món khỏi order.
- **Quy tắc / rủi ro:**
  - Tham số `isServing` có truyền vào panel nhưng không được dùng, nên **bàn Bàn dơ vẫn gọi món được** mà trạng thái giữ nguyên. `[code]`
  - Mỗi món chỉ có một dòng (key = id món) và chưa nhập được ghi chú cho món. `[code]`
  - Gọi món không gửi bếp và không có trạng thái chế biến. `[code]`
- **Nguồn:** `OrderItemsPanel.tsx`, `TableManagement.handleUpdateOrder` `[code]`

---

## F04 – Chuyển bàn

### UC-04.01 Chuyển bàn
- **Actor:** Phục vụ
- **Tiền điều kiện:** Bàn nguồn **Đang phục vụ** (nút Chuyển bàn chỉ bật ở trạng thái này).
- **Luồng chính:**
  1. Bấm "Chuyển bàn". Hệ thống liệt kê các bàn đích đang **Trống sạch** và có số chỗ ≥ số chỗ bàn nguồn.
  2. Chọn bàn đích, nhập lý do (bắt buộc), xác nhận.
  3. Hệ thống:
     - tạo bản ghi `TABLE_TRANSFER` (snapshot khách, số khách, order);
     - **bàn đích** nhận trạng thái, booking và order của bàn nguồn;
     - **bàn nguồn** chuyển sang **Bàn dơ**, xoá booking và order.
- **Ngoại lệ:**
  - E1: chưa chọn bàn đích hoặc chưa nhập lý do → báo lỗi.
  - E2: bàn đích không trống, thiếu chỗ, hoặc trùng bàn nguồn → báo lỗi tương ứng.
- **Ghi chú:**
  - Service cho phép chuyển cả bàn **Đã đặt**, nhưng UI chặn. `[code]`
  - Người chuyển luôn ghi là "Hệ thống". `[code]`
- **Nguồn:** `TransferTableModal.tsx`, `tableTransferService.ts` `[code]`

### UC-04.02 Xem lịch sử chuyển bàn
- **Luồng chính:** Có 2 nơi xem:
  - Tab "Lịch sử chuyển bàn": toàn bộ lịch sử, tìm kiếm, lọc theo tầng và theo mốc thời gian.
  - Modal chi tiết bàn: lịch sử của riêng bàn đó.
- **Nguồn:** `TransferHistory.tsx`, `TransferHistoryModal.tsx` `[code]`

---

## F05 – Thanh toán

### UC-05.01 Thanh toán bàn
- **Actor:** Thu ngân
- **Tiền điều kiện:** Bàn có ít nhất 1 món (nút Thanh toán chỉ bật khi đó).
- **Luồng chính:**
  1. Bấm "Thanh toán" và xác nhận.
  2. Hệ thống hiển thị danh sách món, tạm tính, **VAT 10%** và tổng.
  3. Chọn phương thức: **Tiền mặt / Thẻ / QR**.
  4. Bấm xác nhận. Hệ thống giả lập xử lý trong 1,5 giây, rồi:
     - ghi `PAYMENT_HISTORY` (dùng cho báo cáo);
     - tìm khách theo SĐT trong booking, chưa có thì tạo mới; bàn không có booking thì tạo khách "Khách lẻ";
     - ghi `CUSTOMER_ORDER` và cộng `totalSpent`, `visitCount` cho khách;
     - chuyển bàn sang **Bàn dơ** và xoá order.
- **Ngoại lệ:** Lỗi runtime → toast "Thanh toán thất bại!"; bàn giữ nguyên trạng thái.
- **Quy tắc / rủi ro:**
  - Không tích hợp cổng thanh toán; không nhập tiền khách đưa và không tính tiền thối. `[code]`
  - `paymentStatus` luôn là `completed`; không có huỷ hay hoàn tiền. `[code]`
  - Không có giảm giá hay phí dịch vụ, VAT cố định 10%. `[code]`
  - Booking **không bị xoá** sau thanh toán; chỉ mất khi bàn chuyển về Trống sạch. `[code]`
- **Nguồn:** `PaymentModal.tsx`, `TableManagement.handlePaymentComplete`, `reportService.addPayment`, `customerService.createOrder` `[code]`

---

## F06 – Trạng thái bàn

### UC-06.01 Đổi trạng thái bàn (vận hành)
- **Actor:** Phục vụ, Quản lý
- **Luồng chính:** Chọn trạng thái mới, xác nhận. Hệ thống cập nhật trạng thái:
  - sang **Trống sạch** → xoá booking và order;
  - sang **Đã đặt** → bắt buộc nhập form booking.
- **Quy tắc:** Hiện có **2 bộ quy tắc khác nhau** tuỳ nơi thao tác. Chi tiết ở [restaurant-mpos-ban-an-state-table.md](restaurant-mpos-ban-an-state-table.md).
  - Modal đổi trạng thái (mở khi bàn Bảo trì/Tạm ngưng) dùng **ma trận chuyển trạng thái**.
  - Control trong modal chi tiết bàn cho chọn **mọi trạng thái khác trạng thái hiện tại**. Chỉ chặn Đang phục vụ → Bàn dơ khi còn món.
- **Nguồn:** `StatusChangeModal.tsx`, `TableStatusControl.tsx` `[code]`

### UC-06.02 Dọn bàn
- **Actor:** Phục vụ `[giả định]`
- **Tiền điều kiện:** Bàn **Bàn dơ** (sau khi thanh toán hoặc chuyển bàn).
- **Luồng chính:** Đổi trạng thái sang **Trống sạch**. Hệ thống xoá booking và order còn sót lại.

---

## F07 – Cấu hình bàn

### UC-07.01 Quản lý bàn (thêm / sửa / xoá)
- **Actor:** Quản lý
- **Luồng chính:**
  - **Thêm:** nhập mã bàn, số chỗ, tầng, loại bàn. Bàn mới ở trạng thái **Trống sạch**.
  - **Sửa:** đổi các thông tin trên.
  - **Xoá:** xoá bàn (xoá cứng) và xoá mềm cấu hình bàn.
- **Ngoại lệ:**
  - Thiếu thông tin → "Vui lòng điền đầy đủ thông tin".
  - Tầng đã đủ `maxTables` bàn → báo vượt giới hạn.
  - Xoá bàn không ở trạng thái Trống sạch → "Không thể xóa bàn đang được sử dụng".
- **Ghi chú:**
  - Không kiểm tra trùng mã bàn. `[code]`
  - Danh sách có sắp xếp theo cột. `[code]`
  - Thao tác ghi `TABLE_HISTORY` với người thực hiện là "admin". `[code]`
- **Nguồn:** `TableConfiguration.tsx`, `TableConfigService.ts` `[code]`

### UC-07.02 Đổi trạng thái bàn (quản trị)
- **Luồng chính:** Chọn bàn và trạng thái mới, lưu.
- **Rủi ro:** **Không kiểm tra gì**, đổi được từ bất kỳ trạng thái nào sang bất kỳ trạng thái nào. Booking và order **không** bị xoá, kể cả khi về Trống sạch. `[code]`

### UC-07.03 Quản lý tầng
- **Luồng chính:** Thêm hoặc sửa tầng (tên, mô tả, số bàn tối đa); xoá mềm tầng.
- **Ngoại lệ:** Thiếu tên → báo lỗi. Xoá tầng còn bàn đang được cấu hình → "Không thể xóa tầng đang có bàn được cấu hình".

### UC-07.04 Quản lý loại bàn
- **Luồng chính:** Thêm hoặc sửa loại bàn (tên, mô tả, màu); xoá mềm.
- **Ngoại lệ:** Xoá loại bàn còn bàn đang dùng → "Không thể xóa danh mục đang có bàn được cấu hình".

---

## F08 – Menu

### UC-08.01 Xem / tìm / lọc / sắp xếp menu
- **Luồng chính:** Xem thống kê tổng số món và số món ngừng phục vụ; tìm theo tên; lọc theo danh mục và trạng thái; sắp xếp theo cột.

### UC-08.02 Thêm món
- **Luồng chính:** Nhập tên, giá, danh mục, mô tả và 1 ảnh (không bắt buộc). Món mới có trạng thái **available**.
- **Ngoại lệ:** Thiếu tên hoặc danh mục; giá ≤ 0 → báo lỗi.
- **Ghi chú:** Ảnh lưu dạng data URL ngay trong localStorage, nên dễ vượt quota trình duyệt. `[code]`

### UC-08.03 Sửa món
- **Luồng chính:** Sửa thông tin món; chọn radio **Đang phục vụ / Ngừng phục vụ** (lưu ngay khi chọn). Món ngừng phục vụ không còn trong panel gọi món.

### UC-08.04 Xoá món
- **Luồng chính:** Xác nhận rồi xoá cứng.
- **Ngoại lệ:** Món đang có trong order của bàn nào đó → "Không thể xóa món ăn đang được sử dụng trong đơn hàng!".
- **Ghi chú:** Chỉ kiểm tra order đang mở; lịch sử order đã thanh toán giữ snapshot tên và giá. `[code]`

> Danh mục món (Khai vị, Món chính, Lẩu, Đồ uống, Tráng miệng) đã có hàm CRUD trong `menuService` nhưng **chưa có UI**. `[code]`

---

## F09 – Khách hàng

### UC-09.01 Tìm kiếm khách hàng
- **Luồng chính:** Tìm theo tên, SĐT, mã KH hoặc email; lọc theo khoảng ngày (theo lần đến cuối), phương thức thanh toán, khoảng số tiền.
- **Ghi chú:** Khách được tạo tự động khi thanh toán (UC-05.01); không có màn hình thêm hoặc sửa khách. `[code]`

### UC-09.02 Xem lịch sử order của khách
- **Luồng chính:** Chọn một khách để xem thẻ thông tin (mã KH, tổng chi, số lần đến, lần đầu/cuối) và danh sách order đã thanh toán. Bấm vào một order để xem chi tiết món.

### UC-09.03 Xem thống kê khách hàng
- **Luồng chính:** Xem tổng số khách, tổng doanh thu, giá trị order trung bình, top khách và order gần đây.

---

## F10 – Báo cáo

### UC-10.01 Xem báo cáo tổng hợp
- **Actor:** Quản lý
- **Luồng chính:**
  1. Chọn khoảng thời gian: Hôm nay / Hôm qua / Tuần này / Tháng này / Tuỳ chọn (từ–đến).
  2. Xem 8 tab: Tổng quan · Món ăn yêu thích · Khách hàng · Phương thức thanh toán · Doanh thu theo thời gian · Đơn hàng · Lợi nhuận · Doanh thu theo khu vực.
- **Nguồn dữ liệu:** `PAYMENT_HISTORY` (key `paymentHistory`); service tự sinh dữ liệu mẫu. `[code]`
- **Lỗi hiện trạng / ghi chú:**
  - **Chỉ "Tuỳ chọn" là lọc thật.** Các mốc Hôm nay / Hôm qua / Tuần này / Tháng này đều truyền `undefined`, nên báo cáo luôn lấy **toàn bộ** lịch sử. `[code]` `ReportModule.tsx:70-71`
  - "Lợi nhuận" tính bằng chi phí cố định 60% doanh thu, không có dữ liệu giá vốn. `[code]` `reportService.getProfitAnalytics`
  - Không có xuất file. `[code]`
