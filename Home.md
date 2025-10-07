# 💸 ỨNG DỤNG QUẢN LÝ CHI TIÊU SINH VIÊN

## 💡 MVP Features

### 📋 1. Feature List

Các tính năng cốt lõi trong phiên bản **MVP (Minimum Viable Product)**:

- **Đăng ký / Đăng nhập** – Tạo tài khoản sinh viên và lưu dữ liệu cá nhân.  
- **Nhập chi tiêu (Expense Tracker)** – Ghi nhanh các khoản chi hằng ngày (ăn uống, đi lại, học tập…).  
- **Đặt ngân sách (Budget Setting)** – Tạo ngân sách giới hạn cho từng tuần/tháng.  
- **Cảnh báo vượt ngân sách (Alert System)** – Thông báo khi chi tiêu vượt quá giới hạn đã đặt.  
- **Thống kê cơ bản (Statistics Overview)** – Hiển thị tổng chi theo ngày / tuần / tháng bằng biểu đồ đơn giản.  
- **Lưu trữ cục bộ (Local Storage)** – Dữ liệu được lưu trên thiết bị (sử dụng AsyncStorage).  

---

### 📈 2. Impact–Effort Matrix

| Feature                         | Impact (1–5) | Effort (1–5) | Priority | Notes |
|----------------------------------|--------------|--------------|----------|-------|
| Đăng ký / Đăng nhập              | 5            | 3            | ⭐ High   | Cần để bảo mật và lưu dữ liệu người dùng |
| Nhập chi tiêu                    | 5            | 2            | ⭐ High   | Tính năng chính, thao tác thường xuyên |
| Đặt ngân sách                    | 4            | 3            | Medium   | Hỗ trợ người dùng kiểm soát chi tiêu |
| Cảnh báo vượt ngân sách          | 4            | 4            | Medium   | Bổ sung giá trị, cần logic xử lý thêm |
| Thống kê cơ bản (biểu đồ)        | 3            | 3            | Medium   | Giúp người dùng nhìn tổng quan chi tiêu |
| Lưu trữ cục bộ (Offline mode)    | 3            | 2            | ⭐ High   | Giúp app hoạt động ổn định không cần mạng |

**Giải thích:**  
👉 Các tính năng có **Impact cao – Effort thấp** (như *Nhập chi tiêu*, *Đăng nhập*, *Lưu trữ cục bộ*) được chọn cho bản **MVP đầu tiên**.  
Các tính năng khác sẽ được phát triển ở phiên bản mở rộng sau khi có phản hồi người dùng.

---

### 💬 3. MVP Justification

| Lý do chọn | Mô tả |
|-------------|--------|
| 🎯 **Tập trung vào nhu cầu cốt lõi** | Sinh viên cần ghi lại chi tiêu và xem tổng kết, nên “Ghi chi tiêu” và “Thống kê” là trọng tâm. |
| 🔐 **Bảo vệ dữ liệu người dùng** | Cần xác thực tài khoản để đồng bộ và đảm bảo riêng tư. |
| 💰 **Kiểm soát chi tiêu thông minh** | Ngân sách và cảnh báo giúp người dùng tránh chi quá tay. |
| 📊 **Phản hồi nhanh và dễ mở rộng** | Ứng dụng nhẹ, chạy tốt trên Expo Go và dễ thêm tính năng sau này. |

---

## 🧭 User Flows


### 🔹 User Flow 1 – Đăng ký / Đăng nhập

**Người dùng:** Sinh viên mới sử dụng ứng dụng lần đầu.  

**Mục tiêu:** Tạo tài khoản hoặc đăng nhập để bắt đầu ghi chi tiêu.  

#### Các bước thao tác:
1. Mở app.  
2. Chọn “Đăng ký” (nếu chưa có tài khoản).  
3. Nhập email, mật khẩu → xác nhận.  
4. Đăng nhập thành công → chuyển đến Dashboard.

<p align = "center">
<img width="960" height="480" alt="Authentication UserFlow" src="https://github.com/user-attachments/assets/24a403bb-1042-47ad-815d-8dc6b5d71dec" />
</p>

---

### 🔹 User Flow 2 – Nhập Chi Tiêu (Expense Tracker)

**Người dùng:** Sinh viên đã đăng nhập.

**Mục tiêu:** Ghi lại các khoản chi tiêu trong ngày.

#### Các bước thao tác:
1. Chọn tab “Ghi Chi Tiêu”.
2. Nhập thông tin: tên khoản chi, số tiền, danh mục (ăn uống, đi lại...).
3. Nhấn “Lưu”.
4. App cập nhật danh sách và tổng chi trong ngày.

<p align = "center">
<img width="960" height="480" alt="Data Entry UserFlow" src="https://github.com/user-attachments/assets/65577d44-07d7-4114-af00-84155d550e03" />
</p>

---

### 🔹 User Flow 3 – Đặt Ngân Sách & Cảnh Báo

**Người dùng:** Sinh viên muốn kiểm soát chi tiêu hàng tháng.

**Mục tiêu:** Đặt giới hạn chi tiêu và nhận cảnh báo khi vượt.

#### Các bước thao tác:
1. Mở tab “Ngân sách”.
2. Nhập số tiền giới hạn.
3. Khi tổng chi vượt ngưỡng → app hiển thị cảnh báo (popup hoặc notification).

<p align = "center">
<img width="960" height="480" alt="Notification UserFlow" src="https://github.com/user-attachments/assets/550ad129-6911-45a5-9884-642cabbe1ed2" />
</p>

---

### 🔹 User Flow 4 – Xem Thống Kê Chi Tiêu

**Người dùng:** Sinh viên muốn xem tổng chi theo thời gian.
**Mục tiêu:** Nắm được thói quen chi tiêu qua biểu đồ trực quan.

#### Các bước thao tác:
1. Mở tab “Thống kê”.
2. Chọn chế độ xem (ngày / tuần / tháng).
3. Ứng dụng hiển thị biểu đồ tròn hoặc cột.

<p align = "center">
<img width="960" height="480" alt="Statistics UserFlow" src="https://github.com/user-attachments/assets/435daca1-66a6-4564-b5ed-67e06c197b95" />
</p>
