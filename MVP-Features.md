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
