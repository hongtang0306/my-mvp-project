# Restaurant mPOS – Bảng định nghĩa trạng thái: BÀN ĂN (AS-IS)

> **Mode: AS-IS.** Dựng lại từ code ở nhánh `main`, commit `7db9f4c`.
> Trạng thái lưu ở `Table.status` (`src/types/table.ts`). Code của trạng thái chính là chuỗi tiếng Việt mà hệ thống lưu.
> **Trạng thái tài liệu: ĐÃ CHỐT.** Diagram: [ban-an-state-diagram.drawio](ban-an-state-diagram.drawio).
> Quyết định ở mục 5:
> (1) "Đã đặt không timeout" được ghi là rủi ro;
> (2) giữ nguyên hiện trạng cho chuyển "Đang phục vụ" sang Bảo trì/Tạm ngưng;
> (3) diagram chỉ vẽ ma trận chính thức, các đường đi tắt ghi bằng note.

## 1. Danh sách status

| Code (giá trị lưu) | Ý nghĩa | Màu trên sơ đồ bàn | Loại |
|---|---|---|---|
| `Trống sạch` | Bàn trống, sẵn sàng đón khách | Trắng | Luồng chính |
| `Đã Đặt` | Đã có booking, khách chưa tới | Vàng | Luồng chính |
| `Đang phục vụ` | Khách đang ngồi, có thể có order | Xanh dương | Luồng chính |
| `Bàn dơ` | Đã thanh toán hoặc chuyển đi, chờ dọn | Đỏ | Luồng chính |
| `Bảo trì` | Bàn hỏng hoặc đang sửa | Cam | Ngoại lệ |
| `Tạm ngưng` | Tạm không sử dụng | Xám | Ngoại lệ |

## 2. Bảng chuyển trạng thái

Bảng này lấy theo quy tắc của `StatusChangeModal.getAvailableStatuses` và các hành động hệ thống tự đổi trạng thái (đặt bàn, gọi món, thanh toán, chuyển bàn).

| # | Actor | Action | Status | Start/End | Nguồn |
|---|---|---|---|---|---|
| 1 | Quản lý | Tạo bàn mới ở "Cấu hình bàn ăn" | `Trống sạch` | **Start** | [tài liệu] `TableConfiguration.handleCreateTable` |
| 2 | Phục vụ | Bấm bàn trống → nhập booking (tên, SĐT 10 số, giờ, số khách) → xác nhận | `Đã Đặt` | | [tài liệu] `TableManagement.handleCreateBooking` |
| 3 | Phục vụ | Huỷ đặt: đổi `Đã Đặt` → `Trống sạch`. Hệ thống xoá booking và order. Không lưu lý do | `Trống sạch` | | [tài liệu] `handleStatusChange` |
| 4 | Phục vụ | Nhận khách: đổi thủ công `Đã Đặt` → `Đang phục vụ` | `Đang phục vụ` | | [tài liệu] `StatusChangeModal` |
| 5 | Hệ thống | Phục vụ lưu order lần đầu cho bàn `Đã Đặt` → hệ thống **tự** chuyển | `Đang phục vụ` | | [tài liệu] `handleUpdateOrder` |
| 6 | Phục vụ | Chuyển bàn – **bàn đích** (`Trống sạch`, đủ chỗ) nhận trạng thái, booking và order của bàn nguồn | `Đang phục vụ` | | [tài liệu] `TransferTableModal.handleConfirmTransfer` |
| 7 | Thu ngân | Thanh toán (bàn phải có món; Tiền mặt/Thẻ/QR; VAT 10%). Hệ thống ghi lịch sử thanh toán và order khách, xoá order của bàn | `Bàn dơ` | | [tài liệu] `PaymentModal`, `handlePaymentComplete` |
| 8 | Phục vụ | Chuyển bàn – **bàn nguồn** `Đang phục vụ` được giải phóng; hệ thống xoá booking và order | `Bàn dơ` | | [tài liệu] `TransferTableModal` |
| 9 | Phục vụ | Dọn bàn: đổi `Bàn dơ` → `Trống sạch`; xoá booking còn sót | `Trống sạch` | | [tài liệu] `handleStatusChange` |
| 10 | Quản lý | Đưa vào bảo trì từ `Trống sạch` / `Đã Đặt` / `Đang phục vụ` / `Bàn dơ` / `Tạm ngưng`. Booking và order **giữ nguyên** | `Bảo trì` | | [tài liệu] `StatusChangeModal` |
| 11 | Quản lý | Tạm ngưng từ `Trống sạch` / `Đã Đặt` / `Đang phục vụ` / `Bàn dơ` / `Bảo trì`. Booking và order **giữ nguyên** | `Tạm ngưng` | | [tài liệu] `StatusChangeModal` |
| 12 | Quản lý | Hoàn tất bảo trì: `Bảo trì` → `Trống sạch`; xoá booking và order | `Trống sạch` | | [tài liệu] `StatusChangeModal` |
| 13 | Quản lý | Mở lại bàn: `Tạm ngưng` → `Trống sạch`; xoá booking và order | `Trống sạch` | | [tài liệu] `StatusChangeModal` |
| 14 | Quản lý | Xoá bàn – chỉ khi bàn `Trống sạch` (xoá cứng bàn, xoá mềm cấu hình) | *(bàn bị xoá)* | **End** | [tài liệu] `TableConfiguration.handleDeleteTable` |

**Bị chặn có chủ đích** [tài liệu]: `Đang phục vụ` → `Bàn dơ` bằng tay khi còn món. Phải đi qua bước Thanh toán (dòng 7).

## 3. Completeness check

| Status | Lối vào | Lối ra | Nhận xét |
|---|---|---|---|
| `Trống sạch` | 1, 3, 9, 12, 13 | 2, 6 (làm bàn đích), 10, 11, 14 | OK |
| `Đã Đặt` | 2 | 3, 4, 5, 10, 11 | ⚠️ **Không có timeout.** Khách không tới thì bàn treo `Đã Đặt` cho tới khi có người huỷ tay |
| `Đang phục vụ` | 4, 5, 6 | 7, 8, 10, 11 | ⚠️ Sang `Bảo trì`/`Tạm ngưng` khi **còn món chưa thanh toán** vẫn được, và khi mở lại về `Trống sạch` thì order bị xoá → **mất doanh thu** |
| `Bàn dơ` | 7, 8 | 9, 10, 11 | OK |
| `Bảo trì` | 10 | 11, 12 | OK |
| `Tạm ngưng` | 11 | 10, 13 | OK |

## 4. Mâu thuẫn & rủi ro trong hiện trạng `[mâu thuẫn]`

Trạng thái bàn đang đổi được ở **3 chỗ với 3 bộ quy tắc khác nhau**:

| Nơi đổi | Khi nào mở | Quy tắc | Rủi ro |
|---|---|---|---|
| `StatusChangeModal` | Bấm vào bàn `Bảo trì` / `Tạm ngưng` | Theo ma trận ở mục 2 | – |
| `TableStatusControl` (trong modal chi tiết bàn) | Bấm vào bàn `Đã Đặt` / `Đang phục vụ` / `Bàn dơ` | **Mọi status khác status hiện tại**; chỉ chặn `Đang phục vụ` → `Bàn dơ` khi còn món | Đi tắt được: `Đang phục vụ` → `Trống sạch` (**xoá order chưa thanh toán**), `Bàn dơ` → `Đang phục vụ`, `Bàn dơ` → `Đã Đặt`… |
| `TableConfiguration` (màn quản trị) | Quản lý đổi trực tiếp | **Không kiểm tra gì** | Về `Trống sạch` mà **không** xoá booking/order → bàn "trống" nhưng còn dữ liệu cũ |

Các điểm khác:
- Bàn `Bàn dơ` vẫn mở được panel gọi món và lưu order; trạng thái không đổi. [tài liệu] `OrderItemsPanel` không dùng `isServing`.
- `tableTransferService.validateTransfer` cho chuyển cả bàn `Đã Đặt`, nhưng UI chỉ bật nút khi `Đang phục vụ`.
- Chưa có phân quyền: actor "Quản lý" ở trên chỉ là vai trò nghiệp vụ, thực tế ai cũng thao tác được.

## 5. Câu hỏi cần PO xác nhận trước khi vẽ

1. Bàn `Đã Đặt` không tự hết hạn – đây là chủ đích hay thiếu sót? (Diagram sẽ ghi chú là rủi ro.)
2. Cho chuyển `Đang phục vụ` → `Bảo trì`/`Tạm ngưng` khi còn món – giữ như hiện trạng?
3. Diagram sẽ vẽ theo **ma trận chính thức** (mục 2). Các đường đi tắt ở mục 4 chỉ ghi bằng note, không vẽ thành mũi tên – đồng ý?
