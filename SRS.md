# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)
## HỆ THỐNG QUẢN LÝ KHÁCH SẠN (HOTEL MANAGEMENT SYSTEM)
### Chuẩn IEEE 830-1998 (Phiên bản Enterprise nâng cao)

---

## 1. GIỚI THIỆU (INTRODUCTION)

### 1.1 Mục đích (Purpose)
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này xác định chi tiết các yêu cầu chức năng, phi chức năng, quy tắc nghiệp vụ, thiết kế hệ thống, cơ sở dữ liệu và kiến trúc của Hệ thống Quản lý Khách sạn (Hotel Management System). Đối tượng sử dụng tài liệu bao gồm:
* **Đội ngũ phát triển (Developers & Architects):** Làm căn cứ để thiết kế và lập trình.
* **Đội ngũ kiểm thử (QA/QC):** Làm căn cứ thiết kế kịch bản kiểm thử (Test Cases).
* **Quản lý dự án (Project Managers):** Theo dõi tiến độ và phạm vi dự án.
* **Khách hàng/Đối tác:** Thống nhất các tính năng và nghiệp vụ cần triển khai.

### 1.2 Phạm vi hệ thống (Scope)
Hệ thống là một giải pháp quản lý khách sạn toàn diện ở mức độ doanh nghiệp (Enterprise), cho phép:
* **Khách hàng (Customer):** Tìm kiếm phòng trống, thực hiện đặt phòng trực tuyến, thanh toán hóa đơn và xem lịch sử giao dịch.
* **Nhân viên lễ tân (Receptionist):** Quản lý trạng thái Booking, tiến hành Check-in, Check-out và hỗ trợ thanh toán.
* **Nhân viên buồng phòng (Housekeeping):** Cập nhật trạng thái dọn dẹp vệ sinh phòng.
* **Kế toán (Accountant):** Quản lý hóa đơn, đối soát thanh toán và xuất báo cáo tài chính.
* **Quản lý (Manager):** Quản lý danh mục phòng, loại phòng, dịch vụ đi kèm và theo dõi hiệu suất doanh thu khách sạn.
* **Quản trị viên (Admin):** Quản trị hệ thống, cấp quyền tài khoản người dùng, cấu hình tham số hệ thống và quản lý sao lưu/khôi phục dữ liệu.

### 1.3 Thuật ngữ & Từ viết tắt (Definitions & Acronyms)
* **SRS (Software Requirements Specification):** Đặc tả yêu cầu phần mềm.
* **BR (Business Rule):** Quy tắc nghiệp vụ bắt buộc.
* **VR (Validation Rule):** Quy tắc xác thực dữ liệu đầu vào.
* **TC (Test Case/Test Scenario):** Kịch bản kiểm thử.
* **RBAC (Role-Based Access Control):** Kiểm soát truy cập dựa trên vai trò.
* **JWT (JSON Web Token):** Phương thức xác thực API không trạng thái (stateless).
* **MFA (Multi-Factor Authentication):** Xác thực đa yếu tố.
* **OTA (Online Travel Agency):** Các đại lý du lịch trực tuyến (như Agoda, Booking.com, v.v.).

### 1.4 Tài liệu tham khảo (References)
* IEEE Std 830-1998 - IEEE Recommended Practice for Software Requirements Specifications.
* Tài liệu thiết kế hệ thống cơ sở dữ liệu quan hệ (RDBMS).
* OWASP Top 10 - Tiêu chuẩn bảo mật ứng dụng web.

---

## 2. MÔ TẢ TỔNG QUAN (OVERALL DESCRIPTION)

### 2.1 Bối cảnh sản phẩm (Product Perspective)
Hệ thống Hotel Management là một hệ thống web/cloud-native độc lập, cung cấp các API RESTful mạnh mẽ phục vụ cho cả Web Application và các ứng dụng Mobile sau này. Hệ thống tích hợp với các dịch vụ bên ngoài như Cổng thanh toán (Payment Gateway), Dịch vụ gửi email/SMS thông báo (Notification Service) và Hệ thống lưu trữ đối tượng (Object Storage).

### 2.2 Chức năng sản phẩm (Product Functions)
Hệ thống cung cấp các nhóm chức năng chính như sơ đồ dưới đây:

```mermaid
graph TD
    subgraph Hotel Management System
        UC1[Đặt phòng Online]
        UC2[Xem lịch sử đặt phòng]
        UC3[Thanh toán hóa đơn]
        UC4[Quản lý Booking]
        UC5[Thực hiện Check-in]
        UC6[Thực hiện Check-out]
        UC7[Cập nhật trạng thái phòng]
        UC8[Quản lý hóa đơn & doanh thu]
        UC9[Quản lý phòng & dịch vụ]
        UC10[Quản lý báo cáo tài chính]
        UC11[Quản trị tài khoản & Phân quyền]
        UC12[Ghi Audit Log]
    end

    Customer[Khách hàng] --> UC1
    Customer --> UC2
    Customer --> UC3

    Receptionist[Lễ tân] --> UC4
    Receptionist --> UC5
    Receptionist --> UC6

    Housekeeping[Buồng phòng] --> UC7

    Accountant[Kế toán] --> UC8
    Accountant --> UC10

    Manager[Quản lý] --> UC9
    Manager --> UC10

    Admin[Quản trị viên] --> UC11
    Admin --> UC12
```

### 2.3 Các lớp người dùng & Tác nhân (User Classes & Actors)
Hệ thống phục vụ 6 vai trò chính:
1. **Customer (Khách hàng):** Tìm phòng, đặt phòng, thanh toán và quản lý thông tin cá nhân.
2. **Receptionist (Lễ tân):** Tiếp nhận yêu cầu check-in/check-out trực tiếp, quản lý booking, hỗ trợ khách hàng tại quầy.
3. **Housekeeping (Nhân viên buồng phòng):** Theo dõi danh sách phòng cần dọn dẹp, cập nhật trạng thái phòng sau khi dọn xong.
4. **Accountant (Kế toán):** Kiểm tra và đối soát các giao dịch thanh toán, quản lý hóa đơn, kết xuất báo cáo doanh thu.
5. **Manager (Quản lý):** Thiết lập chính sách giá, thêm mới/chỉnh sửa cấu hình phòng và dịch vụ, xem các biểu đồ thống kê báo cáo hiệu suất.
6. **Admin (Quản trị viên):** Tạo tài khoản nhân viên, phân quyền, cấu hình hệ thống, theo dõi Audit Log, giám sát sao lưu dữ liệu.

### 2.4 Môi trường vận hành (Operating Environment)
* **Backend:** Chạy trên môi trường JVM (Java 17+) hoặc container hóa bằng Docker/Kubernetes.
* **Database:** PostgreSQL làm RDBMS chính, Redis làm In-Memory Cache.
* **Client App:** Hỗ trợ các trình duyệt phổ biến như Google Chrome, Mozilla Firefox, Microsoft Edge, Safari.

### 2.5 Các ràng buộc (Constraints)
* Hệ thống phải tuân thủ nghiêm ngặt các quy tắc bảo mật dữ liệu cá nhân của khách hàng.
* Mọi giao dịch tài chính phải được đảm bảo tính toàn vẹn (ACID Transactions) thông qua xử lý đồng thời (Concurrency Control).

---

## 3. YÊU CẦU CHỨC NĂNG CHI TIẾT (FUNCTIONAL REQUIREMENTS)

### 3.1 Quản lý Đặt phòng (Booking Management)
* **Tìm kiếm phòng:** Khách hàng có thể tìm kiếm phòng trống theo thời gian nhận phòng, trả phòng và số lượng khách.
* **Tạo Booking:** Khách hàng hoặc lễ tân có thể chọn một hoặc nhiều phòng trong cùng một đơn đặt phòng. Hệ thống tự động tạo mã Booking duy nhất và tính toán tổng chi phí phòng tạm tính.
* **Hủy đặt phòng:** Cho phép hủy phòng trực tuyến dựa trên chính sách hủy phòng (BR-11).

### 3.2 Quản lý Phòng (Room Management)
* **Cấu hình loại phòng (RoomType):** Thiết lập sức chứa tối đa, các tiện ích đi kèm và giá cơ bản của loại phòng.
* **Cấu hình phòng (Room):** Thiết lập số phòng, tầng và liên kết tới loại phòng cụ thể.
* **Trạng thái phòng:** Quản lý vòng đời trạng thái phòng gồm: `Available` (Trống), `Occupied` (Đang có khách), `Cleaning` (Đang dọn dẹp), `Maintenance` (Đang bảo trì).

### 3.3 Nhận phòng và Trả phòng (Check-in/Check-out)
* **Check-in:** Xác nhận khách hàng nhận phòng, kiểm tra giấy tờ tùy thân và đổi trạng thái phòng sang `Occupied`.
* **Check-out:** Kiểm tra chi phí phát sinh, lập hóa đơn thanh toán (Invoice), thu tiền từ khách và cập nhật trạng thái phòng sang `Cleaning` (BR-09).

### 3.4 Quản lý Hóa đơn & Thanh toán (Payment & Invoice Management)
* **Xuất hóa đơn:** Hóa đơn ghi nhận đầy đủ chi phí thuê phòng và dịch vụ phát sinh trong quá trình lưu trú.
* **Thanh toán nhiều đợt:** Hỗ trợ khách hàng đặt cọc trước và thanh toán phần còn lại khi check-out (Quan hệ Invoice - Payment là 1:N).
* **Phương thức thanh toán:** Hỗ trợ Tiền mặt, Thẻ tín dụng, Chuyển khoản ngân hàng hoặc ví điện tử thông qua cổng thanh toán liên kết.

### 3.5 Quản lý Người dùng & Phân quyền (User & Access Management)
* Đăng ký, đăng nhập và phân quyền truy cập hệ thống theo đúng vai trò sử dụng RBAC.
* Admin có quyền vô hiệu hóa (lock) tài khoản nhân viên hoặc thay đổi quyền hạn tương ứng.

---

## 4. YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS)

### 4.1 Hiệu năng (Performance)
* **Thời gian phản hồi:** Thời gian phản hồi cho các yêu cầu đọc dữ liệu thông thường (như tìm kiếm phòng trống) phải dưới 500ms đối với 95% các yêu cầu dưới điều kiện tải bình thường.
* **Hỗ trợ truy cập đồng thời:** Hệ thống phải chịu tải tối thiểu 1,000 người dùng hoạt động đồng thời (Concurrent Users) mà không làm suy giảm hiệu năng đáng kể.

### 4.2 Bảo mật (Security)
* Toàn bộ dữ liệu truyền tải qua mạng phải được mã hóa bằng giao thức HTTPS (TLS 1.3).
* Mật khẩu của người dùng phải được băm bằng thuật toán BCrypt với Salt độ khó cao.
* Xác thực API thông qua JWT (Access Token + Refresh Token).

### 4.3 Độ sẵn sàng (Availability)
* Hệ thống phải đạt mức độ sẵn sàng tối thiểu 99.9% (Uptime).
* Áp dụng cơ chế dự phòng (Failover) đối với Database để tự động phục hồi khi có sự cố xảy ra.

### 4.4 Khả năng mở rộng (Scalability)
* Thiết kế Backend dạng Microservices/Modular Monolith giúp dễ dàng scale ngang (Horizontal Scaling) các dịch vụ có tải lớn như Booking Service và Room Service.

### 4.5 Nhật ký hệ thống & Audit Log (Logging & Auditing)
* Hệ thống ghi log chi tiết các thao tác nhạy cảm (Đăng nhập, Thay đổi quyền, Hóa đơn, Đặt phòng) phục vụ mục đích giám sát an ninh thông tin.

### 4.6 Sao lưu dữ liệu (Backup)
* Dữ liệu cơ sở dữ liệu PostgreSQL phải được sao lưu tự động hàng ngày (Daily Auto-Backup) vào lúc 02:00 AM và được lưu trữ an toàn trên Object Storage bên ngoài (như AWS S3 hoặc MinIO).

---

## 5. USER STORIES

| ID | Vai trò (Actor) | Yêu cầu (User Story) | Tiêu chí chấp nhận (Acceptance Criteria) |
|---|---|---|---|
| **US-01** | **Customer** | Tôi muốn tìm kiếm phòng trống theo ngày nhận/trả phòng. | Hệ thống lọc ra các phòng ở trạng thái Available và không bị trùng lịch đặt phòng khác. |
| **US-02** | **Customer** | Tôi muốn đặt trực tuyến một phòng gia đình cho kì nghỉ. | Tạo Booking thành công, nhận email xác nhận kèm mã đặt phòng. |
| **US-03** | **Receptionist** | Tôi muốn thực hiện check-in cho khách hàng khi họ đến. | Hệ thống đổi trạng thái Booking thành Checked-In và đổi trạng thái phòng thành Occupied. |
| **US-04** | **Housekeeping** | Tôi muốn cập nhật trạng thái phòng sau khi dọn sạch. | Trạng thái phòng chuyển từ Cleaning sang Available. |
| **US-05** | **Accountant** | Tôi muốn kiểm tra danh sách hóa đơn chưa thanh toán. | Hiển thị bộ lọc hóa đơn theo trạng thái và cho phép xuất file Excel báo cáo. |
| **US-06** | **Manager** | Tôi muốn cập nhật giá phòng vào dịp nghỉ lễ. | Giá phòng mới được cập nhật trên hệ thống và áp dụng cho các booking tạo từ thời điểm đó. |
| **US-07** | **Admin** | Tôi muốn khóa tài khoản của một nhân viên đã nghỉ việc. | Tài khoản bị vô hiệu hóa ngay lập tức và không thể đăng nhập hoặc gọi API nữa. |

---

## 6. DANH SÁCH & ĐẶC TẢ USE CASE (USE CASES & DIAGRAMS)

### 6.1 Sơ đồ Hoạt động đặt phòng (Activity Diagram)

```mermaid
stateDiagram-v2
    [*] --> NhapThongTin: Khách hàng nhập thông tin đặt phòng
    NhapThongTin --> KiemTraPhong: Kiểm tra phòng trống theo ngày (BR-02)
    state KiemTraPhong {
        [*] --> TruocNgayCheckIn: Ngày Check-out > Check-in? (BR-03)
        TruocNgayCheckIn --> HopLe: Hợp lệ
        TruocNgayCheckIn --> KhongHopLe: Không hợp lệ
    }
    KiemTraPhong --> YeuCauNhapLai: Ngày không hợp lệ
    YeuCauNhapLai --> NhapThongTin
    KiemTraPhong --> ChonPhong: Ngày hợp lệ & Có phòng trống
    ChonPhong --> DienThongTinCaNhan: Cung cấp thông tin cá nhân (BR-05)
    DienThongTinCaNhan --> KiemTraThongTin: Kiểm tra định dạng dữ liệu (VR-01->03)
    KiemTraThongTin --> DatPhongThanhCong: Hợp lệ -> Lưu Booking
    KiemTraThongTin --> DienThongTinCaNhan: Không hợp lệ
    DatPhongThanhCong --> [*]
```

### 6.2 Sơ đồ Tuần tự quy trình Check-in (Sequence Diagram)

```mermaid
sequenceDiagram
    autonumber
    actor R as Receptionist
    participant UI as Front-end App
    participant APIGW as API Gateway
    participant BS as Booking Service
    participant RS as Room Service
    participant DB as Database

    R->>UI: Nhập thông tin Check-in (Booking ID)
    UI->>APIGW: Request Check-in (Booking ID)
    APIGW->>BS: Forward Check-in Request
    BS->>BS: Kiểm tra trạng thái Booking (BR-06)
    alt Booking đã bị hủy
        BS-->>APIGW: Trả về lỗi (Booking đã hủy)
        APIGW-->>UI: Hiển thị lỗi "Không thể check-in booking đã hủy"
        UI-->>R: Hiển thị thông báo lỗi
    else Booking hợp lệ
        BS->>RS: Yêu cầu cập nhật trạng thái phòng thành "Occupied"
        RS->>DB: Update Room Status = 'Occupied'
        DB-->>RS: Update Success
        RS-->>BS: Room Status Updated
        BS->>DB: Update Booking Status = 'Checked-In'
        DB-->>BS: Update Success
        BS-->>APIGW: Check-in Success Response
        APIGW-->>UI: Hiển thị kết quả thành công
        UI-->>R: Báo Check-in thành công & giao chìa khóa
    end
```

---

## 7. THIẾT KẾ CƠ SỞ DỮ LIỆU (DATABASE DESIGN)

Cơ sở dữ liệu được thiết kế đạt chuẩn hóa 3NF để tối ưu hóa hiệu năng lưu trữ và tránh lặp dữ liệu. RoomType được tách riêng thành một bảng quản lý tiện ích và cấu hình sức chứa. Đơn đặt phòng (Booking) hỗ trợ đặt nhiều phòng thông qua bảng chi tiết đặt phòng (`booking_details`).

### 7.1 Sơ đồ Quan hệ Thực thể (ERD Diagram)

```mermaid
erDiagram
    ROLE {
        int id PK
        string role_name
        string description
    }
    USER {
        int id PK
        string username
        string password_hash
        string email
        string phone
        string full_name
        int role_id FK
        boolean is_active
    }
    CUSTOMER {
        int id PK
        string full_name
        string email
        string phone
        string identity_number
        string address
    }
    ROOM_TYPE {
        int id PK
        string type_name
        string description
        decimal base_price
        int capacity
    }
    ROOM {
        int id PK
        string room_number
        int room_type_id FK
        string status
        string floor
    }
    BOOKING {
        int id PK
        int customer_id FK
        datetime booking_date
        datetime check_in_date
        datetime check_out_date
        string status
    }
    BOOKING_DETAIL {
        int id PK
        int booking_id FK
        int room_id FK
        decimal price_at_booking
    }
    INVOICE {
        int id PK
        int booking_id FK
        decimal total_amount
        string status
        datetime created_at
    }
    SERVICE {
        int id PK
        string service_name
        decimal price
        string description
    }
    INVOICE_DETAIL {
        int id PK
        int invoice_id FK
        string item_type
        int item_id
        int quantity
        decimal unit_price
        decimal subtotal
    }
    PAYMENT {
        int id PK
        int invoice_id FK
        datetime payment_date
        decimal amount
        string payment_method
        string transaction_id
        string status
    }
    AUDIT_LOG {
        int id PK
        int user_id FK
        datetime action_time
        string action
        string ip_address
        string details
        string result
    }

    USER }|--|| ROLE : "has"
    CUSTOMER ||--o{ BOOKING : "places"
    BOOKING ||--|{ BOOKING_DETAIL : "contains"
    ROOM ||--o{ BOOKING_DETAIL : "is reserved in"
    ROOM_TYPE ||--|{ ROOM : "categorizes"
    BOOKING ||--|| INVOICE : "generates"
    INVOICE ||--|{ INVOICE_DETAIL : "has"
    INVOICE ||--o{ PAYMENT : "receives"
    USER ||--o{ AUDIT_LOG : "triggers"
```

### 7.2 Chi tiết cấu trúc các bảng dữ liệu

#### 1. Bảng `roles` (Vai trò)
* `id` (INT, PK): Mã vai trò.
* `role_name` (VARCHAR(50), UNIQUE): Tên vai trò (ADMIN, CUSTOMER, RECEPTIONIST, v.v.).
* `description` (VARCHAR(255)): Mô tả vai trò.

#### 2. Bảng `users` (Tài khoản nhân viên/quản trị)
* `id` (INT, PK): Mã tài khoản.
* `username` (VARCHAR(50), UNIQUE): Tên đăng nhập.
* `password_hash` (VARCHAR(255)): Mật khẩu đã được băm.
* `email` (VARCHAR(100), UNIQUE): Địa chỉ email.
* `phone` (VARCHAR(15)): Số điện thoại.
* `full_name` (VARCHAR(100)): Họ tên đầy đủ.
* `role_id` (INT, FK): Liên kết đến bảng `roles`.
* `is_active` (BOOLEAN): Trạng thái hoạt động của tài khoản.

#### 3. Bảng `customers` (Khách hàng)
* `id` (INT, PK): Mã khách hàng.
* `full_name` (VARCHAR(100)): Họ tên khách hàng.
* `email` (VARCHAR(100), UNIQUE): Địa chỉ email.
* `phone` (VARCHAR(15)): Số điện thoại liên hệ.
* `identity_number` (VARCHAR(20), UNIQUE): Số CMND/CCCD hoặc Hộ chiếu.
* `address` (VARCHAR(255)): Địa chỉ thường trú.

#### 4. Bảng `room_types` (Loại phòng)
* `id` (INT, PK): Mã loại phòng.
* `type_name` (VARCHAR(50)): Tên loại phòng (Deluxe, Suite, Standard, v.v.).
* `description` (TEXT): Mô tả chi tiết.
* `base_price` (DECIMAL(12, 2)): Giá thuê cơ bản mỗi đêm.
* `capacity` (INT): Sức chứa tối đa (số người lớn/trẻ em).

#### 5. Bảng `rooms` (Phòng)
* `id` (INT, PK): Mã phòng.
* `room_number` (VARCHAR(10), UNIQUE): Số phòng (ví dụ: 101, 204).
* `room_type_id` (INT, FK): Liên kết đến bảng `room_types`.
* `status` (VARCHAR(20)): Trạng thái phòng (`Available`, `Occupied`, `Cleaning`, `Maintenance`).
* `floor` (VARCHAR(10)): Tầng.

#### 6. Bảng `bookings` (Thông tin đặt phòng)
* `id` (INT, PK): Mã Booking.
* `customer_id` (INT, FK): Khách hàng thực hiện đặt phòng.
* `booking_date` (DATETIME): Thời gian đặt phòng.
* `check_in_date` (DATE): Ngày nhận phòng dự kiến.
* `check_out_date` (DATE): Ngày trả phòng dự kiến.
* `status` (VARCHAR(20)): Trạng thái đặt phòng (`Pending`, `Confirmed`, `Checked-In`, `Checked-Out`, `Cancelled`).

#### 7. Bảng `booking_details` (Chi tiết các phòng trong Booking)
* `id` (INT, PK): Mã chi tiết.
* `booking_id` (INT, FK): Liên kết đến bảng `bookings`.
* `room_id` (INT, FK): Liên kết đến bảng `rooms`.
* `price_at_booking` (DECIMAL(12, 2)): Giá phòng áp dụng tại thời điểm đặt (để đối chiếu nếu giá thay đổi sau này).

#### 8. Bảng `invoices` (Hóa đơn)
* `id` (INT, PK): Mã hóa đơn.
* `booking_id` (INT, FK): Liên kết đến bảng `bookings`.
* `total_amount` (DECIMAL(12, 2)): Tổng tiền cần thanh toán.
* `status` (VARCHAR(20)): Trạng thái hóa đơn (`Unpaid`, `Partially-Paid`, `Paid`).
* `created_at` (DATETIME): Ngày giờ xuất hóa đơn.

#### 9. Bảng `services` (Dịch vụ)
* `id` (INT, PK): Mã dịch vụ.
* `service_name` (VARCHAR(100)): Tên dịch vụ (Giặt là, Spa, Đồ uống, v.v.).
* `price` (DECIMAL(12, 2)): Đơn giá dịch vụ.
* `description` (VARCHAR(255)): Mô tả dịch vụ.

#### 10. Bảng `invoice_details` (Chi tiết các hạng mục trên hóa đơn)
* `id` (INT, PK): Mã chi tiết hạng mục.
* `invoice_id` (INT, FK): Liên kết đến bảng `invoices`.
* `item_type` (VARCHAR(20)): Loại hạng mục (`ROOM_CHARGE` hoặc `SERVICE_USE`).
* `item_id` (INT): ID phòng hoặc ID dịch vụ tương ứng.
* `quantity` (INT): Số lượng hoặc số đêm lưu trú.
* `unit_price` (DECIMAL(12, 2)): Đơn giá tại thời điểm sử dụng.
* `subtotal` (DECIMAL(12, 2)): Thành tiền của hạng mục này.

#### 11. Bảng `payments` (Lịch sử thanh toán giao dịch)
* `id` (INT, PK): Mã giao dịch thanh toán.
* `invoice_id` (INT, FK): Liên kết đến bảng `invoices`.
* `payment_date` (DATETIME): Thời gian thực hiện thanh toán.
* `amount` (DECIMAL(12, 2)): Số tiền thanh toán thực tế đợt này.
* `payment_method` (VARCHAR(50)): Phương thức thanh toán (Cash, Credit Card, Bank Transfer, QR Code).
* `transaction_id` (VARCHAR(100)): Mã tham chiếu giao dịch của cổng thanh toán.
* `status` (VARCHAR(20)): Trạng thái giao dịch (`Success`, `Pending`, `Failed`).

#### 12. Bảng `audit_logs` (Nhật ký kiểm toán)
* `id` (INT, PK): Mã bản ghi log.
* `user_id` (INT, FK): ID người dùng thực hiện thao tác.
* `action_time` (DATETIME): Thời gian thực hiện hành động.
* `action` (VARCHAR(100)): Tên hành động (đăng nhập, sửa booking, tạo hóa đơn, v.v.).
* `ip_address` (VARCHAR(45)): Địa chỉ IP của máy khách.
* `details` (TEXT): Nội dung chi tiết các thay đổi.
* `result` (VARCHAR(20)): Kết quả thực hiện (`Success` hoặc `Failure`).

---

## 8. KIẾN TRÚC HỆ THỐNG (SYSTEM ARCHITECTURE)

Hệ thống được thiết kế theo hướng kiến trúc Enterprise phân rã thành các Microservices độc lập giao tiếp thông qua API Gateway, sử dụng Redis làm cơ chế lưu Cache bộ nhớ đệm và Message Queue (Kafka/RabbitMQ) để truyền tin bất đồng bộ.

```mermaid
graph TB
    subgraph Client Layer
        Web[Web Client - React/NextJS]
        Mobile[Mobile App - Flutter/Native]
    end

    subgraph Gateway Layer
        APIGW[API Gateway - Spring Cloud Gateway / Kong]
        OAuth2[OAuth2/OIDC Auth Server]
    end

    subgraph Service Layer
        BookingSvc[Booking Service]
        RoomSvc[Room Service]
        PaymentSvc[Payment Service]
        NotifSvc[Notification Service]
        ReportSvc[Report Service]
    end

    subgraph Integration & Cache Layer
        Redis[(Redis Cache)]
        Kafka{Kafka / RabbitMQ}
        S3[Object Storage - MinIO/S3]
    end

    subgraph Database Layer
        BookingDB[(Booking DB - PostgreSQL)]
        RoomDB[(Room DB - PostgreSQL)]
        PaymentDB[(Payment DB - PostgreSQL)]
    end

    Web & Mobile -->|HTTPS| APIGW
    APIGW -->|Authenticate| OAuth2
    APIGW --> BookingSvc
    APIGW --> RoomSvc
    APIGW --> PaymentSvc
    APIGW --> ReportSvc

    BookingSvc & RoomSvc & PaymentSvc --> Redis
    BookingSvc & PaymentSvc & RoomSvc -->|Publish Events| Kafka
    Kafka -->|Consume Events| NotifSvc
    Kafka -->|Consume Events| ReportSvc
    ReportSvc --> S3

    BookingSvc --> BookingDB
    RoomSvc --> RoomDB
    PaymentSvc --> PaymentDB
```

---

## 9. THIẾT KẾ REST API (REST API DESIGN)

| Module | Method | API Endpoint | Mô tả | Quyền truy cập |
|---|---|---|---|---|
| **Auth** | `POST` | `/api/v1/auth/login` | Đăng nhập hệ thống, trả về JWT Token & Refresh Token | Public |
| **Auth** | `POST` | `/api/v1/auth/refresh` | Sử dụng Refresh Token để cấp lại Access Token mới | Public |
| **Rooms** | `GET` | `/api/v1/rooms/search` | Tìm phòng trống dựa trên ngày check-in/out và số người | Public |
| **Rooms** | `POST` | `/api/v1/rooms` | Thêm mới một phòng ngủ vào hệ thống | Manager |
| **Rooms** | `PUT` | `/api/v1/rooms/{id}/status` | Cập nhật trạng thái dọn dẹp vệ sinh phòng | Housekeeping, Receptionist |
| **Bookings** | `POST` | `/api/v1/bookings` | Tạo một Booking đặt phòng mới | Customer, Receptionist |
| **Bookings** | `PUT` | `/api/v1/bookings/{id}/checkin` | Xác nhận check-in cho khách hàng khi họ nhận phòng | Receptionist |
| **Bookings** | `PUT` | `/api/v1/bookings/{id}/cancel` | Hủy đặt phòng theo chính sách khách sạn | Customer, Receptionist |
| **Payments** | `POST` | `/api/v1/payments` | Tạo giao dịch thanh toán cho hóa đơn (toàn bộ hoặc đặt cọc) | Customer, Receptionist |
| **Reports** | `GET` | `/api/v1/reports/revenue` | Lấy dữ liệu báo cáo doanh thu theo mốc thời gian | Accountant, Manager |
| **Admin** | `PUT` | `/api/v1/admin/users/{id}/lock` | Vô hiệu hóa hoặc kích hoạt lại tài khoản nhân viên | Admin |

---

## 10. QUY TẮC NGHIỆP VỤ (BUSINESS RULES)

* **BR-01:** Khách hàng chỉ được đặt phòng còn ở trạng thái `Available`.
* **BR-02:** Một phòng không được phép có hai Booking trùng khoảng thời gian lưu trú (hệ thống phải khóa transaction kiểm tra trùng lặp).
* **BR-03:** Ngày Check-out phải lớn hơn ngày Check-in thực tế.
* **BR-04:** Mỗi Booking phải thuộc về đúng một khách hàng duy nhất.
* **BR-05:** Khách hàng phải cung cấp đầy đủ thông tin cá nhân (Họ tên, Email, Số điện thoại) trước khi xác nhận đặt phòng.
* **BR-06:** Không được phép thực hiện thủ tục Check-in khi Booking đó đã bị hủy.
* **BR-07:** Không được phép Check-in trước thời gian quy định của khách sạn trừ khi được người quản lý (Manager) phê duyệt.
* **BR-08:** Không được phép hoàn tất thủ tục Check-out nếu hóa đơn liên quan chưa được thanh toán đầy đủ (Invoice status phải là `Paid`).
* **BR-09:** Sau khi hoàn thành Check-out, trạng thái phòng phải tự động chuyển sang `Cleaning` và chỉ trở lại `Available` sau khi Housekeeping xác nhận dọn dẹp xong.
* **BR-10:** Giá phòng được áp dụng cố định theo loại phòng và bảng chính sách giá tại thời điểm đặt phòng thành công.
* **BR-11:** Khách hàng chỉ được hoàn tiền đặt cọc khi yêu cầu hủy đáp ứng chính sách hủy phòng của khách sạn (ví dụ: trước 24 giờ).
* **BR-12:** Chỉ Quản trị viên (Admin) mới có quyền cấp phát vai trò hoặc vô hiệu hóa tài khoản của người dùng khác.
* **BR-13:** Mọi thao tác thay đổi dữ liệu quan trọng (hóa đơn, đặt phòng, cấu hình giá, phân quyền) phải được ghi chi tiết vào Audit Log.
* **BR-14:** Chỉ nhân viên được phân công (Housekeeping, Receptionist) mới được phép cập nhật trạng thái hoạt động của phòng.
* **BR-15:** Báo cáo doanh thu và tài chính nhạy cảm chỉ được phép truy cập bởi Quản lý (Manager) và Kế toán (Accountant).

---

## 11. YÊU CẦU BẢO MẬT (SECURITY REQUIREMENTS)

### 11.1 Authentication (Xác thực)
* Người dùng bắt buộc phải đăng nhập thành công trước khi truy cập bất cứ màn hình hay gọi API nghiệp vụ nào của hệ thống.
* Mật khẩu lưu trữ bắt buộc phải được băm qua thuật toán **BCrypt** với Salt ngẫu nhiên.
* Phiên làm việc (Session) của người dùng sẽ tự động kết thúc (Hết hạn Access Token) sau 30 phút không có hoạt động tương tác nào được ghi nhận.

### 11.2 Authorization (Phân quyền)
Áp dụng cơ chế kiểm soát truy cập dựa trên vai trò (RBAC) với sự phân quyền nghiêm ngặt:
* **Customer:** Đặt phòng, xem lịch sử đặt phòng của bản thân, thực hiện thanh toán trực tuyến hóa đơn của mình.
* **Receptionist:** Quản lý danh sách đặt phòng, cập nhật check-in, check-out, tiếp nhận yêu cầu thanh toán trực tiếp của khách.
* **Housekeeping:** Xem danh sách phòng cần vệ sinh, cập nhật trạng thái phòng thành sạch sẽ (`Available`).
* **Accountant:** Tra cứu hóa đơn khách sạn, ghi nhận các khoản thu chi, xuất báo cáo tài chính.
* **Manager:** Quản trị danh mục phòng, thay đổi đơn giá, xem toàn bộ báo cáo doanh thu tổng quan.
* **Admin:** Quản trị người dùng hệ thống, phân quyền, cấu hình hệ thống và thực hiện sao lưu/khôi phục dữ liệu.

### 11.3 JSON Web Token (JWT)
* Giao tiếp REST API sử dụng JWT đã ký bằng thuật toán bảo mật an toàn **HS256**.
* Access Token có thời hạn sử dụng tối đa là 60 phút. Refresh Token được lưu trữ bảo mật dùng để cấp lại Access Token tự động khi hết hạn.

### 11.4 SQL Injection, XSS & CSRF Prevention
* **SQL Injection:** 100% truy vấn dữ liệu phải sử dụng Spring Data JPA/Hibernate ORM hoặc Prepared Statement. Tuyệt đối không ghép chuỗi SQL thủ công với tham số truyền vào từ Client.
* **XSS (Cross-Site Scripting):** Mọi dữ liệu do người dùng nhập lên phải được lọc kỹ (sanitise) trước khi hiển thị trên giao diện hoặc lưu vào cơ sở dữ liệu.
* **CSRF (Cross-Site Request Forgery):** Bật cơ chế phòng chống CSRF đối với toàn bộ các biểu mẫu web truyền thống. Sử dụng cấu hình CORS chỉ cho phép các domain được định cấu hình trước gọi API.

---

## 12. QUY TẮC KIỂM TRA DỮ LIỆU (VALIDATION RULES)

| Mã quy tắc | Trường thông tin | Quy tắc kiểm tra (Validation Rules) |
|---|---|---|
| **VR-01** | Full Name | Không được để trống, độ dài không được vượt quá 100 ký tự. |
| **VR-02** | Email | Phải tuân thủ đúng định dạng RFC 5322 và không trùng lặp trên hệ thống. |
| **VR-03** | Phone | Chỉ bao gồm các chữ số, độ dài giới hạn từ 10 đến 15 ký tự. |
| **VR-04** | Password | Đạt tối thiểu 8 ký tự, bắt buộc chứa chữ hoa, chữ thường, số và ít nhất 1 ký tự đặc biệt. |
| **VR-05** | Check-in Date | Phải lớn hơn hoặc bằng ngày hiện tại hệ thống (ngày đặt phòng). |
| **VR-06** | Check-out Date | Phải lớn hơn ngày Check-in Date tối thiểu 1 ngày. |
| **VR-07** | Room Capacity | Tổng số lượng khách hàng thực tế không được phép vượt quá sức chứa của loại phòng đã chọn. |
| **VR-08** | Booking Date | Khoảng thời gian đặt phòng không được chồng lấn với bất kỳ booking hợp lệ nào khác của cùng một phòng. |
| **VR-09** | Payment Amount | Số tiền giao dịch gửi lên bắt buộc phải lớn hơn 0. |
| **VR-10** | Payment Method | Chỉ chấp nhận các giá trị hợp lệ trong cấu hình (`Cash`, `Credit Card`, `Bank Transfer`, `QR Code`). |
| **VR-11** | Room Price | Đơn giá phòng hoặc phí dịch vụ phải lớn hơn hoặc bằng 0. |
| **VR-12** | Invoice Total | Tổng tiền hóa đơn phải bằng tổng chi phí phòng cộng với tổng chi phí các dịch vụ phát sinh thực tế. |

---

## 13. KỊCH BẢN KIỂM THỬ (TEST SCENARIOS)

### 13.1 Positive Test Cases (Kiểm thử chức năng đúng)

| TC ID | Mô tả kịch bản | Kết quả mong đợi |
|---|---|---|
| **TC-01** | Thực hiện đặt phòng trống với các thông tin cá nhân và ngày đặt phòng hợp lệ. | Đặt phòng thành công, mã Booking được sinh ra và trạng thái Booking chuyển sang `Confirmed` hoặc `Pending`. |
| **TC-02** | Lễ tân thực hiện thủ tục Check-in cho Booking đang ở trạng thái hợp lệ. | Hệ thống chuyển trạng thái Booking thành `Checked-In`, trạng thái phòng chuyển sang `Occupied`. |
| **TC-03** | Khách hàng thực hiện thanh toán hóa đơn bằng thẻ tín dụng thông qua cổng thanh toán trực tuyến. | Giao dịch báo thành công, trạng thái hóa đơn đổi sang `Paid`, hệ thống gửi email xác nhận thanh toán. |
| **TC-04** | Người quản lý (Manager) thêm một phòng mới vào danh mục hệ thống. | Phòng mới được lưu thành công vào cơ sở dữ liệu với trạng thái mặc định ban đầu là `Available`. |
| **TC-05** | Quản trị viên (Admin) tạo một tài khoản nhân viên lễ tân mới và gán vai trò tương ứng. | Tài khoản được tạo thành công, có thể đăng nhập bằng mật khẩu mặc định và thực hiện các chức năng của Lễ tân. |

### 13.2 Negative Test Cases (Kiểm thử xử lý lỗi và phân quyền)

| TC ID | Mô tả kịch bản | Kết quả mong đợi |
|---|---|---|
| **TC-06** | Khách hàng cố tình gửi yêu cầu đặt phòng trùng ngày với phòng đã được đặt trước đó. | Hệ thống ngăn chặn giao dịch, trả về thông báo lỗi "Phòng đã có người đặt trong thời gian này". |
| **TC-07** | Đăng nhập hệ thống với mật khẩu không chính xác. | Đăng nhập thất bại, hệ thống báo lỗi thông tin xác thực sai và không cấp Token truy cập. |
| **TC-08** | Lễ tân cố tình thực hiện Check-out khi hóa đơn thanh toán vẫn chưa được thanh toán hết (`Unpaid`). | Hệ thống từ chối Check-out theo quy tắc BR-08, yêu cầu thanh toán trước khi trả phòng. |
| **TC-09** | Nhập email sai định dạng (ví dụ: `myemail@com` hoặc trống `@`) khi đăng ký tài khoản. | Hệ thống từ chối xử lý và hiển thị thông báo lỗi kiểm tra định dạng email theo quy định VR-02. |
| **TC-10** | Tài khoản nhân viên buồng phòng (Housekeeping) gửi yêu cầu lấy dữ liệu báo cáo tài chính doanh thu. | API Gateway chặn yêu cầu và trả về mã lỗi HTTP `403 Forbidden` do không đủ phân quyền truy cập. |

### 13.3 Boundary Test Cases (Kiểm thử giá trị biên)

| TC ID | Mô tả kịch bản | Kết quả mong đợi |
|---|---|---|
| **TC-11** | Thực hiện đặt một phòng với số lượng người đúng bằng giới hạn tối đa (Capacity) của loại phòng đó. | Yêu cầu được hệ thống chấp nhận và đặt phòng bình thường. |
| **TC-12** | Đặt phòng Deluxe với số lượng người vượt quá sức chứa tối đa của phòng 1 người. | Hệ thống từ chối và yêu cầu khách hàng chọn phòng lớn hơn hoặc đặt thêm phòng. |
| **TC-13** | Tạo tài khoản người dùng với mật khẩu có độ dài đúng bằng 8 ký tự. | Hệ thống chấp nhận mật khẩu vì thỏa mãn điều kiện độ dài tối thiểu của quy tắc VR-04. |
| **TC-14** | Tạo tài khoản người dùng với mật khẩu chỉ có độ dài 7 ký tự. | Hệ thống từ chối và báo lỗi mật khẩu phải có độ dài từ 8 ký tự trở lên. |
| **TC-15** | Thực hiện Check-out đúng vào ngày hẹn trả phòng (Check-out Date) ghi trên Booking. | Hệ thống chấp nhận và thực hiện tính toán chi phí lưu trú chính xác. |
| **TC-16** | Đặt lịch nhận phòng vào ngày trước ngày nhận phòng thực tế (ví dụ: check-out trước check-in). | Hệ thống từ chối ngay lập tức do vi phạm quy tắc ngày Check-out phải lớn hơn ngày Check-in. |

---

## 14. PHÂN TÍCH RỦI RO (RISK ANALYSIS)

### 14.1 Rủi ro nghiệp vụ (Business Risks)

| Mã rủi ro | Mô tả rủi ro | Mức độ | Biện pháp giảm thiểu rủi ro |
|---|---|---|---|
| **BRK-01** | Đặt phòng trùng lặp (Double Booking) khi hai người dùng cùng ấn nút đặt một phòng tại cùng một giây. | Cao | Sử dụng cơ chế khóa dữ liệu (Pessimistic/Optimistic Locking) trong Database khi thực hiện giao dịch đặt phòng. |
| **BRK-02** | Định giá phòng không chính xác do xung đột chính sách giá mùa lễ tết. | Trung bình | Xây dựng cơ chế kiểm soát tập trung (Centralized Pricing Module) và ghi nhật ký thay đổi lịch sử giá. |
| **BRK-03** | Khách hàng đặt phòng ảo rồi hủy sát giờ làm thiệt hại doanh thu phòng trống. | Trung bình | Yêu cầu đặt cọc trước (ví dụ: 30% giá trị Booking) và áp dụng chính sách phạt tiền nếu hủy muộn. |

### 14.2 Rủi ro kỹ thuật (Technical Risks)

| Mã rủi ro | Mô tả rủi ro | Mức độ | Biện pháp giảm thiểu rủi ro |
|---|---|---|---|
| **TRK-01** | Sự cố mất kết nối cơ sở dữ liệu làm gián đoạn toàn bộ hoạt động khách sạn. | Cao | Cấu hình mô hình DB Cluster (Primary-Replica), thiết lập cơ chế tự động chuyển đổi dự phòng (Automatic Failover). |
| **TRK-02** | Hiệu năng hệ thống giảm sút nghiêm trọng vào giờ cao điểm khi lượng truy cập tăng vọt. | Cao | Triển khai cache Redis cho các thông tin truy vấn phòng trống, áp dụng bộ cân bằng tải (Load Balancer). |
| **TRK-03** | Lỗi kết nối hoặc mất phản hồi từ cổng thanh toán trực tuyến bên ngoài. | Trung bình | Áp dụng mô hình Circuit Breaker (như Resilience4j) để ngăn chặn thảm họa lan truyền và thiết lập cơ chế đối soát tự động. |

### 14.3 Rủi ro bảo mật (Security Risks)

| Mã rủi ro | Mô tả rủi ro | Mức độ | Biện pháp giảm thiểu rủi ro |
|---|---|---|---|
| **SRK-01** | Bị tấn công SQL Injection dẫn đến rò rỉ cơ sở dữ liệu. | Cao | Tuyệt đối không ghép chuỗi SQL, sử dụng ORM và Prepared Statements cho tất cả các câu truy vấn cơ sở dữ liệu. |
| **SRK-02** | Người dùng bị đánh cắp tài khoản đăng nhập hệ thống. | Cao | Khóa tài khoản sau 5 lần nhập sai mật khẩu liên tiếp, khuyến khích kích hoạt MFA cho các tài khoản quản lý và admin. |
| **SRK-03** | Nhân viên nội bộ thay đổi trái phép dữ liệu doanh thu hoặc phòng. | Cao | Ghi log tất cả các hành động nhạy cảm vào bảng Audit Log và phân quyền chặt chẽ thông qua phân cấp RBAC. |

---

## 15. HƯỚNG PHÁT TRIỂN TƯƠNG LAI (FUTURE ENHANCEMENTS)

Nhằm nâng cấp hệ thống đạt chất lượng vận hành dịch vụ đẳng cấp thế giới, các tính năng sau sẽ được phát triển trong các phiên bản tiếp theo:
1. **Mobile Application:** Xây dựng ứng dụng di động dành riêng cho Khách hàng để họ tự quản lý kỳ nghỉ, và ứng dụng cho Nhân viên dọn phòng để cập nhật trạng thái phòng theo thời gian thực dễ dàng hơn.
2. **AI Room Recommendation:** Sử dụng trí tuệ nhân tạo gợi ý nâng cấp loại phòng, đề xuất các gói dịch vụ gia tăng cá nhân hóa cho từng khách hàng dựa trên lịch sử lưu trú trước đây.
3. **Dynamic Pricing Engine:** Thuật toán tự động điều chỉnh giá phòng dựa trên nhu cầu thị trường, tỷ lệ lấp đầy phòng thực tế và thông tin thời tiết/ngày nghỉ lễ theo thời gian thực.
4. **OTA Integration API:** Tích hợp trực tiếp với các nền tảng bán phòng lớn trên thế giới (Agoda, Booking.com, Airbnb) để đồng bộ lịch phòng trống và đặt phòng tự động.
5. **Self Check-in Kiosk:** Triển khai các máy tính bảng tự phục vụ tại sảnh khách sạn cho phép khách hàng tự quét hộ chiếu/CCCD để nhận phòng và nhận thẻ phòng tự động.
6. **Digital Room Key:** Tích hợp ứng dụng di động với hệ thống khóa điện tử của khách sạn để mở cửa phòng thông qua kết nối Bluetooth hoặc NFC trên điện thoại thông minh.

---

## 16. KẾT LUẬN (CONCLUSION)

Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này đã mô tả một bức tranh toàn cảnh và chi tiết về mặt nghiệp vụ lẫn kỹ thuật cho dự án **Hotel Management System**. Việc tuân thủ cấu trúc chuẩn IEEE 830-1998 cùng với các cải tiến thiết kế mức Enterprise đảm bảo hệ thống có khả năng mở rộng cao, vận hành an toàn và đáp ứng hoàn hảo các mục tiêu kinh doanh của khách sạn trong tương lai. Đội ngũ phát triển và kiểm thử sẽ sử dụng tài liệu này làm căn cứ chính thức xuyên suốt vòng đời phát triển phần mềm.
