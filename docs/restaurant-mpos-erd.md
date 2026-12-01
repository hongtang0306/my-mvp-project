# Restaurant mPOS – ERD (AS-IS)

> Dựng lại từ code ở nhánh `main`, commit `7db9f4c`. Hệ thống **chưa có backend/DB**: mỗi "bảng" dưới đây là một key JSON trong `localStorage` của trình duyệt. Quan hệ giữa các bảng chỉ là **quan hệ logic** do code tự join; không có ràng buộc khoá ngoại.

## 1. Sơ đồ

```mermaid
erDiagram
    FLOOR ||--o{ RESTAURANT_TABLE : "floorId"
    TABLE_CATEGORY ||--o{ RESTAURANT_TABLE : "categoryId"
    RESTAURANT_TABLE ||--o| TABLE_CONFIG : "tableId"
    FLOOR ||--o{ TABLE_CONFIG : "floorId"
    TABLE_CATEGORY ||--o{ TABLE_CONFIG : "categoryId"
    RESTAURANT_TABLE ||--o{ TABLE_HISTORY : "tableId"
    RESTAURANT_TABLE ||--o| BOOKING : "nhúng: booking"
    RESTAURANT_TABLE ||--o{ ORDER_ITEM : "nhúng: orderItems[]"
    MENU_ITEM ||--o{ ORDER_ITEM : "id = menuItem.id"
    MENU_CATEGORY ||--o{ MENU_ITEM : "categoryId"
    RESTAURANT_TABLE ||--o{ TABLE_TRANSFER : "sourceTableId"
    RESTAURANT_TABLE ||--o{ TABLE_TRANSFER : "targetTableId"
    CUSTOMER ||--o{ CUSTOMER_ORDER : "customerId"
    RESTAURANT_TABLE ||--o{ CUSTOMER_ORDER : "tableId"
    CUSTOMER_ORDER ||--|{ CUSTOMER_ORDER_ITEM : "nhúng: orderItems[]"
    MENU_ITEM ||--o{ CUSTOMER_ORDER_ITEM : "menuItemId"
    RESTAURANT_TABLE ||--o{ PAYMENT_HISTORY : "tableCode (không có id)"

    RESTAURANT_TABLE {
        string id PK
        string code "VD: T1-01"
        string zone "tên tầng, dư thừa với floorId"
        int seats
        string status "6 giá trị, xem file state"
        string floorId FK
        string categoryId FK
        object booking "nhúng, tuỳ chọn"
        array orderItems "nhúng, tuỳ chọn"
        bool isActive
        string createdAt
        string updatedAt
        string updatedBy
    }
    BOOKING {
        string customerName
        string phoneNumber "10 chữ số"
        string reservationTime
        int numberOfGuests
        string specialNotes
    }
    ORDER_ITEM {
        string id "= MenuItem.id"
        string name "snapshot"
        int price "snapshot"
        int quantity
        string category "tên danh mục, snapshot"
        string notes
        array images
    }
    FLOOR {
        string id PK
        string name
        string description
        int maxTables
        bool isActive "xoá mềm"
        string createdAt
        string updatedAt
        string updatedBy
    }
    TABLE_CATEGORY {
        string id PK
        string name "loại bàn"
        string description
        string color
        bool isActive "xoá mềm"
        string createdAt
        string updatedAt
        string updatedBy
    }
    TABLE_CONFIG {
        string id PK
        string tableId FK
        string floorId FK
        string categoryId FK
        bool isActive "xoá mềm"
        string createdAt
        string updatedAt
        string updatedBy
    }
    TABLE_HISTORY {
        string tableId FK
        string action "booking|status_change|payment|create|update|delete"
        string timestamp
        string details
        string updatedBy
    }
    MENU_CATEGORY {
        string id PK "kv, mc, l, du, tm"
        string name
        string description
    }
    MENU_ITEM {
        string id PK
        string name
        string description
        int price "lớn hơn 0"
        string categoryId FK
        string status "available|unavailable"
        array images "tối đa 1 ảnh, data URL"
        string createdAt
        string updatedAt
        string updatedBy
    }
    TABLE_TRANSFER {
        string id PK
        string sourceTableId FK
        string sourceTableCode
        string targetTableId FK
        string targetTableCode
        string reason "bắt buộc"
        string transferredBy "luôn = Hệ thống"
        string transferredAt
        string sourceTableStatus
        string targetTableStatus
        string sourceFloorName
        string targetFloorName
        string customerName "snapshot"
        int numberOfGuests "snapshot"
        array orderItems "snapshot"
    }
    CUSTOMER {
        string id PK
        string customerCode "tự sinh"
        string name
        string phone "unique logic"
        string email
        int totalSpent
        int visitCount
        string firstVisit
        string lastVisit
        string createdAt
        string updatedAt
        string updatedBy
    }
    CUSTOMER_ORDER {
        string id PK
        string customerId FK
        string tableId FK
        string tableCode
        string orderDate
        int totalAmount "đã gồm VAT"
        string paymentMethod "cash|card|qr"
        string paymentStatus "luôn = completed"
        string notes
        string createdAt
        string updatedAt
        string updatedBy
    }
    CUSTOMER_ORDER_ITEM {
        string id PK
        string orderId FK
        string menuItemId FK
        string name
        int quantity
        int price
        int totalPrice
        string category
    }
    PAYMENT_HISTORY {
        string tableCode
        int subtotal
        int tax "10% subtotal"
        int total
        string paymentMethod "cash|card|qr"
        string paymentStatus "luôn = completed"
        string timestamp
        array orderItems "snapshot"
        object bookingInfo "snapshot"
        string startTime
        string endTime
    }
```

## 2. Bảng ↔ key localStorage ↔ nơi xử lý

| Entity | Key localStorage | Service / component ghi | Ghi chú |
|---|---|---|---|
| RESTAURANT_TABLE (+ BOOKING, ORDER_ITEM nhúng) | `restaurant-tables` | `TableManagement.tsx`, `TransferTableModal.tsx`, `TableConfiguration.tsx`, `TableConfigService` | Booking và order nằm luôn trong bản ghi bàn, **không có bảng Order riêng** khi đang phục vụ |
| FLOOR | `restaurant-floors` | `TableConfigService` | Xoá mềm (`isActive=false`) |
| TABLE_CATEGORY | `restaurant-table-categories` | `TableConfigService` | Xoá mềm |
| TABLE_CONFIG | `restaurant-table-configs` | `TableConfigService` | Trùng thông tin floorId/categoryId với bàn |
| TABLE_HISTORY | `restaurant-table-history` | `TableConfigService.addHistory` | Chỉ ghi khi tạo/sửa/xoá cấu hình bàn |
| MENU_ITEM | `restaurant-menu` | `menuService` | Xoá cứng |
| MENU_CATEGORY | `restaurant-categories` | `menuService` | 5 danh mục mặc định, chưa có UI quản lý |
| TABLE_TRANSFER | `restaurant-table-transfers` | `tableTransferService` | |
| CUSTOMER | `restaurant-customers` | `customerService` | Tạo lúc thanh toán |
| CUSTOMER_ORDER (+ ITEM nhúng) | `restaurant-customer-orders` | `customerService.createOrder` | Tạo lúc thanh toán |
| PAYMENT_HISTORY | `paymentHistory` | `reportService.addPayment` | Nguồn dữ liệu cho báo cáo |

## 3. Điểm cần lưu ý khi dựng lại / migrate

1. **Một lần thanh toán ghi ra 2 nơi**: `PAYMENT_HISTORY` (dùng cho báo cáo) và `CUSTOMER_ORDER` (dùng cho lịch sử khách hàng). Hai nguồn này không liên kết với nhau bằng id, nên số liệu có thể lệch nhau.
2. **`PAYMENT_HISTORY` chỉ lưu `tableCode`**, không lưu `tableId`. Đổi mã bàn là báo cáo theo bàn bị đứt.
3. **Khách vãng lai**: thanh toán bàn không có booking sẽ tạo một `CUSTOMER` tên "Khách lẻ" với phone `anonymous-<timestamp>`. Mỗi lần như vậy sinh thêm một bản ghi rác.
4. **Thông tin vị trí bàn lặp lại**: `zone` (tên tầng), `floorId` và `TABLE_CONFIG.floorId` cùng mô tả một thứ.
5. **`ORDER_ITEM.id` dùng luôn `MenuItem.id`**, nên mỗi món chỉ xuất hiện một dòng mỗi bàn và không ghi chú riêng được cho từng lần gọi.
6. **Code chết có kiểu dữ liệu khác**: `src/types.ts`, `src/types/index.ts`, `src/data/*.json`, `src/pages/*` (trừ `CustomerHistoryPage`) và `src/components/TableManagement/*` định nghĩa Table/Order/Reservation theo mô hình cũ (`available/occupied/...`). Các file này không được import nên không đưa vào ERD.
