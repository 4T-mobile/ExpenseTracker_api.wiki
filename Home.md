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



<!-- notionvc: 3319779c-ff9f-4fe3-ba21-1a384424c6e2 -->

<p align = "center">
<img width="960" height="480" alt="Statistics UserFlow" src="https://github.com/user-attachments/assets/435daca1-66a6-4564-b5ed-67e06c197b95" />
</p>

---
# II. MÔ HÌNH KINH DOANH

## 1. Thông tin hệ thống

| Tên hệ thống | Ứng dụng Quản lý Chi tiêu Sinh viên |
|--------------|-------------------------------------|
| Địa điểm | Các trường đại học tại Việt Nam |
| Thông tin liên hệ | - SĐT: 0123456789<br>- Email: toan.le3008biot@hcmut.edu.vn<br>- Website: spendwise.com.vn<br>- Mạng xã hội: SpendWise SV |
| Lĩnh vực kinh doanh | Ứng dụng quản lý tài chính |

## 2. Khung tuyển bổ giá trị

| Thành phần | Mô tả |
|------------|-------|
| Lợi ích | - Quản lý chi tiêu hiệu quả<br>- Tiết kiệm thời gian<br>- Kiểm soát tài chính<br>- Hình thành thói quen tốt |
| Khó khăn | - Thiếu ý thức quản lý tài chính<br>- Khó kiểm soát chi tiêu<br>- Thường xuyên vượt ngân sách<br>- Không có công cụ phù hợp |
| Việc làm của khách hàng | - Ghi chép chi tiêu<br>- Lập kế hoạch tài chính<br>- Theo dõi ngân sách<br>- Phân tích thói quen<br>- Tiết kiệm |
| Giải pháp tạo lợi ích | - Giao diện đơn giản<br>- Nhập liệu nhanh<br>- Cảnh báo tự động<br>- Thống kê trực quan |
| Giải pháp giảm khó khăn | - Miễn phí<br>- Đăng ký đơn giản<br>- Hoạt động offline<br>- Giao diện thân thiện |
| Sản phẩm | - Ứng dụng mobile<br>- Ghi chép chi tiêu<br>- Đặt ngân sách<br>- Thống kê<br>- Cảnh báo |

## 3. Khung mô hình kinh doanh

### BUSINESS MODEL CANVAS

| Đối tác chính | Hoạt động chính | Tuyển bổ giá trị | Mối quan hệ khách hàng | Phân khúc khách hàng |
|---------------|-----------------|------------------|------------------------|----------------------|
| -Trường đại học, cao đẳng<br>-Hội sinh viên<br>-Ngân hàng, ví điện tử<br>-Dịch vụ sinh viên (nhà trọ, quán ăn) | -Phát triển và bảo trì ứng dụng<br>-Nghiên cứu hành vi chi tiêu<br>-Marketing<br>-Hỗ trợ người dùng<br>-Thu thập phản hồi | -Miễn phí, dễ dùng<br>-Kiểm soát chi tiêu<br>-Cảnh báo thông minh<br>-Thống kê trực quan<br>-Hoạt động offline<br>-Bảo mật | -Hỗ trợ qua email, chatbot, mạng xã hội<br>-Cộng đồng người dùng<br>-Hướng dẫn chi tiết<br>-Cập nhật dựa trên phản hồi | Sinh viên đại học và cao đẳng:<br>-Độ tuổi 18-25<br>-Thu nhập hạn chế<br>-Cần quản lý tài chính |
| | **Nguồn lực chính**<br>-Đội ngũ phát triển<br>-Dữ liệu người dùng<br>-Công nghệ: React Native, AsyncStorage<br>-Marketing online | | **Kênh**<br>-App Store, Google Play<br>-Website<br>-Mạng xã hội<br>-Quảng cáo tại trường<br>-Hợp tác Hội SV | |

| Cơ cấu chi phí | Dòng doanh thu |
|----------------|----------------|
| -Phát triển ứng dụng<br>-Bảo trì server<br>-Marketing và quảng cáo<br>-Vận hành và hỗ trợ<br>-Chi phí đối tác | -Phiên bản Premium (tính năng nâng cao)<br>-Quảng cáo trong ứng dụng<br>-Hoa hồng từ đối tác (ngân hàng, ví điện tử)<br>-Dịch vụ phân tích cho doanh nghiệp |
---

## Market Research
### Market Overview
<ul>
<li><strong>Trend:</strong> Personal finance management apps are gaining popularity due to rising financial literacy awareness and the need for budgeting among young people.</li>
<li><strong>Target Audience:</strong> University and college students aged <em><strong>18–25</strong></em>, managing limited monthly budgets, allowances, or part-time incomes.</li>
<li><strong>Pain Points:</strong>
<ul>
<li>Hard to track daily small expenses (food, transport, etc.)</li>
<li>Lack of habit in budgeting or saving</li>
<li>Confusion about where money goes monthly</li>
<li>Inconsistent tools (spreadsheets, notes, etc.)</li>
</ul>
</li>
</ul>

---

### Existing Competitors

App Name | Key Features | Pros | Cons | Target Audience
-- | -- | -- | -- | --
Money Lover (Vietnam) | Expense tracking, budget, report, cloud sync | Localized, easy UI, VN currency | Many ads in free version, too many advanced options | Students & working adults
Spendee | Shared wallets, expense categorization, colorful charts | Good UX, visual | Requires subscription for full features | General users
Mint | Bank sync, bills, credit monitoring | Very detailed insights | U.S.-focused, not localized for VN | Working professionals
Wallet by BudgetBakers | Multi-device sync, budgets, goal tracking | Cross-platform | Too complex for casual users | Adults
SinhVienMoney (local startup) | Simple daily expense log | Tailored for students | Limited analytics | Students


<p><strong>Gap:</strong></p>
<p>Most existing apps are <em><strong>too complex</strong></em> or <em><strong>not student-centric</strong></em>. There’s room for a lightweight, localized, simple app focused on <strong>daily spending and alerts</strong>.</p>

---

### 3. Unique Value Proposition (UVP)
<blockquote>
<p>“A simple, offline-first money tracker that helps students control their spending habits through smart alerts and visual summaries.”</p>
</blockquote>
<ul>
<li><strong>Offline-first:</strong> Works without internet (using AsyncStorage).</li>
<li><strong>Smart budget alerts:</strong> Warns before overspending weekly/monthly.</li>
<li><strong>Visual summaries:</strong> Quick daily/weekly charts (not overcomplicated).</li>
<li><strong>Localized:</strong> Vietnamese language, VND currency, familiar UX.</li>
</ul>

---

### 4. Market Size (Vietnam Context)
<ul>
<li><strong>~1.7</strong> million university students (source: Vietnam MoET, 2023)</li>
<li><strong>90%</strong> use smartphones daily; <strong>~70%</strong> use finance-related apps (banking, payments)</li>
<li>Potential TAM (Total Addressable Market): ~1.2 million students</li>
<li>Primary channels: university communities, Zalo/Facebook groups, campus marketing</li>
</ul>

---

### 5. User Persona Example
<p><strong>Name:</strong> Linh, 20, 2nd-year student at HCMUT</p>
<p><strong>Behavior:</strong> Spends mostly on food, coffee, and transport. Uses Excel occasionally but forgets to update.</p>
<p><strong>Needs:</strong> Easy way to track daily expenses, get alerts when overspending, see quick summaries.</p>
<p><strong>Pain:</strong> “I don’t know where my money goes each month.”</p>

---

### 6. Market Opportunities
<ul>
<li>Lack of <strong>Vietnamese student-focused</strong> financial apps.</li>
<li>Integration potential with <strong>e-wallets (Momo, ZaloPay)</strong> in later phases.</li>
<li>Awareness campaigns around “Smart Spending Student” challenges.</li>
</ul>

---

### 7. Future Expansion
<ul>
<li>Cloud sync for multi-device access</li>
<li>AI spending advice (using historical data)</li>
<li>Gamified saving goals (streaks, rewards)</li>
</ul>
