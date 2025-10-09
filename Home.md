# 💸 STUDENT EXPENSE MANAGEMENT APPLICATION

## 💡 MVP Features

### 📋 1. Feature List

Core features included in the **MVP (Minimum Viable Product)** version:

* **Sign Up / Login** – Create student accounts and store personal data.
* **Expense Tracker** – Quickly log daily expenses (food, transport, study, etc.).
* **Budget Setting** – Set weekly or monthly spending limits.
* **Budget Exceed Alert System** – Notify users when expenses exceed the set limit.
* **Basic Statistics Overview** – Display total expenses by day / week / month with simple charts.
* **Local Storage** – Data saved locally on device (using AsyncStorage).

---

### 📈 2. Impact–Effort Matrix

| Feature                      | Impact (1–5) | Effort (1–5) | Priority | Notes                                              |
| ---------------------------- | ------------ | ------------ | -------- | -------------------------------------------------- |
| Sign Up / Login              | 5            | 3            | ⭐ High   | Required for user authentication and data security |
| Expense Tracker              | 5            | 2            | ⭐ High   | Core feature, used frequently                      |
| Budget Setting               | 4            | 3            | Medium   | Helps users control spending                       |
| Budget Exceed Alert          | 4            | 4            | Medium   | Adds value, requires extra logic                   |
| Basic Statistics (Charts)    | 3            | 3            | Medium   | Gives users spending overview                      |
| Local Storage (Offline Mode) | 3            | 2            | ⭐ High   | Ensures app stability without internet             |

**Explanation:**
👉 Features with **high impact – low effort** (such as *Expense Tracker*, *Login*, *Local Storage*) are prioritized for the **initial MVP release**.
Other features will be expanded in later versions based on user feedback.

---

### 💬 3. MVP Justification

| Reason                          | Description                                                                                              |
| ------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 🎯 **Focus on core needs**      | Students mainly need to record and review their expenses, so "Expense Logging" and "Statistics" are key. |
| 🔐 **User data protection**     | Authentication ensures secure, private, and synchronized data.                                           |
| 💰 **Smart spending control**   | Budgets and alerts help users avoid overspending.                                                        |
| 📊 **Lightweight and scalable** | Runs smoothly on Expo Go and allows easy feature expansion later.                                        |

---

## 🧭 User Flows

### 🔹 User Flow 1 – Sign Up / Login

**User:** First-time student using the app.
**Goal:** Create an account or log in to start tracking expenses.

#### Steps:

1. Open the app.
2. Select "Sign Up" (if no account yet).
3. Enter email and password → confirm.
4. Upon successful login → redirected to Dashboard.

<p align="center">
<img width="960" height="480" alt="Authentication UserFlow" src="https://github.com/user-attachments/assets/24a403bb-1042-47ad-815d-8dc6b5d71dec" />
</p>

---

### 🔹 User Flow 2 – Record Expense (Expense Tracker)

**User:** Logged-in student.
**Goal:** Log daily expenses.

#### Steps:

1. Open the "Record Expense" tab.
2. Enter details: expense name, amount, and category (food, transport, etc.).
3. Press "Save."
4. App updates the daily list and total spending.

<p align="center">
<img width="960" height="480" alt="Data Entry UserFlow" src="https://github.com/user-attachments/assets/65577d44-07d7-4114-af00-84155d550e03" />
</p>

---

### 🔹 User Flow 3 – Set Budget & Alerts

**User:** Student aiming to manage monthly spending.
**Goal:** Set a spending limit and get alerts when exceeding it.

#### Steps:

1. Open the "Budget" tab.
2. Enter the spending limit.
3. When total expenses exceed the threshold → app displays a warning (popup or notification).

<p align="center">
<img width="960" height="480" alt="Notification UserFlow" src="https://github.com/user-attachments/assets/550ad129-6911-45a5-9884-642cabbe1ed2" />
</p>

---

### 🔹 User Flow 4 – View Expense Statistics

**User:** Student reviewing spending history.
**Goal:** Understand spending habits through visual charts.

#### Steps:

1. Open the "Statistics" tab.
2. Select view mode (day / week / month).
3. App displays pie or bar charts.

<p align="center">
<img width="960" height="480" alt="Statistics UserFlow" src="https://github.com/user-attachments/assets/435daca1-66a6-4564-b5ed-67e06c197b95" />
</p>

---

# 🧩 BUSINESS MODEL

## 1. System Information

| Item           | Description                                                                                                                                                  |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| System Name    | Student Expense Management App                                                                                                                               |
| Location       | Universities and colleges across Vietnam                                                                                                                     |
| Contact Info   | - Phone: 0123456789<br>- Email: toan.le3008biot@hcmut.edu.vn<br>- Website: spendwise.com.vn<br>- Social: SpendWise SV |
| Business Field | Personal finance management application                                                                                                                      |

---

## 2. Value Proposition Canvas

| Component      | Description                                                                                                     |
| -------------- | --------------------------------------------------------------------------------------------------------------- |
| Benefits       | - Effective expense control<br>- Time-saving<br>- Financial discipline<br>- Builds good habits                  |
| Pains          | - Lack of financial awareness<br>- Hard to control expenses<br>- Frequently overspending<br>- No suitable tools |
| Customer Jobs  | - Record spending<br>- Plan finances<br>- Track budgets<br>- Analyze habits<br>- Save money                     |
| Gain Creators  | - Simple interface<br>- Fast data entry<br>- Auto alerts<br>- Visual analytics                                  |
| Pain Relievers | - Free<br>- Easy registration<br>- Works offline<br>- User-friendly design                                      |
| Product        | - Mobile app<br>- Expense logging<br>- Budget setting<br>- Statistics<br>- Alerts                               |

---

## 3. Business Model Canvas

| Key Partners                                                                                                             | Key Activities                                                                                                             | Value Proposition                                                                                             | Customer Relationships                                                                                                                 | Customer Segments                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| - Universities & colleges<br>- Student associations<br>- Banks & e-wallets<br>- Student service providers (dorms, cafés) | - App development & maintenance<br>- Spending behavior research<br>- Marketing<br>- User support<br>- Feedback collection  | - Free & easy to use<br>- Smart budget control<br>- Visual analytics<br>- Works offline<br>- Secure & private | - Support via email, chatbot, social media<br>- User community<br>- Detailed guides<br>- Feature updates from feedback                 | University & college students:<br>- Age 18–25<br>- Limited income<br>- Need personal finance management |
|                                                                                                                          | **Key Resources**<br>- Development team<br>- User data<br>- Technologies: React Native, AsyncStorage<br>- Online marketing |                                                                                                               | **Channels**<br>- App Store, Google Play<br>- Website<br>- Social media<br>- On-campus promotion<br>- Student association partnerships |                                                                                                         |

| Cost Structure                                                                                                      | Revenue Streams                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| - App development<br>- Server maintenance<br>- Marketing & advertising<br>- Operations & support<br>- Partner costs | - Premium version (advanced features)<br>- In-app advertising<br>- Partner commissions (banks, wallets)<br>- Analytics service for businesses |

---

## 📊 Market Research

### Market Overview

* **Trend:** Personal finance management apps are growing due to increasing financial awareness and demand for budgeting tools among young people.
* **Target Audience:** University and college students aged **18–25**, managing limited monthly budgets or part-time income.
* **Pain Points:**

  * Hard to track daily small expenses (food, transport, etc.)
  * Lack of saving/budgeting habits
  * Unclear monthly spending overview
  * Inconsistent tools (spreadsheets, notes, etc.)

---

### Existing Competitors

| App Name                      | Key Features                                   | Pros                                   | Cons                                                | Target Audience           |
| ----------------------------- | ---------------------------------------------- | -------------------------------------- | --------------------------------------------------- | ------------------------- |
| Money Lover (Vietnam)         | Expense tracking, budgets, reports, cloud sync | Localized, user-friendly, supports VND | Many ads in free version, too many advanced options | Students & working adults |
| Spendee                       | Shared wallets, categories, colorful charts    | Great UX, visual interface             | Subscription required for full features             | General users             |
| Mint                          | Bank sync, bills, credit monitoring            | Detailed insights                      | U.S.-focused, not localized for VN                  | Working professionals     |
| Wallet by BudgetBakers        | Multi-device sync, goal tracking               | Cross-platform                         | Too complex for casual users                        | Adults                    |
| SinhVienMoney (local startup) | Simple daily expense log                       | Student-focused                        | Limited analytics                                   | Students                  |

**Gap:**
Most existing apps are **too complex** or **not student-focused**. There's room for a lightweight, localized app focused on **daily expense tracking and alerts**.

---

### 3. Unique Value Proposition (UVP)

> "A simple, offline-first money tracker that helps students control their spending habits through smart alerts and visual summaries."

* **Offline-first:** Works without internet (using AsyncStorage)
* **Smart budget alerts:** Warns before overspending weekly/monthly
* **Visual summaries:** Simple charts, not overcomplicated
* **Localized:** Vietnamese language, VND currency, familiar interface

---

### 4. Market Size (Vietnam Context)

* ~**1.7 million** university students (source: Vietnam MoET, 2023)
* **90%** use smartphones daily; **~70%** use finance-related apps
* **Potential TAM:** ~1.2 million students
* **Marketing Channels:** University communities, Zalo/Facebook groups, campus promotions

---

### 5. User Persona Example

**Name:** Linh, 20, 2nd-year student at HCMUT
**Behavior:** Spends mainly on food, coffee, and transport. Uses Excel sometimes but forgets to update.
**Needs:** Simple daily expense tracker, spending alerts, quick summaries.
**Pain Point:** "I don't know where my money goes each month."

---

### 6. Market Opportunities

* Lack of **Vietnamese student-focused** finance apps
* Potential integration with **e-wallets (Momo, ZaloPay)**
* Campus campaigns promoting "Smart Spending Student" challenges

---

### 7. Future Expansion

* Cloud sync for multi-device access
* AI-powered spending insights (based on history)
* Gamified saving goals (streaks, rewards)

---