# TrackExpense 💰

A full-stack Expense Tracker web application built to help users manage their income, expenses, and financial dashboard in one place.

## ✨ Features
- **User Management:** Account handling and authentication (`userController`, `userModel`, middleware)
- **Income Tracking:** Add, view, and manage income records
- **Expense Tracking:** Log, organize, and track daily expenses
- **Dashboard Analytics:** Overview of income, expenses, and balance
- **Excel Export / Details:** Support for `expense_details.xlsx` and `income_details.xlsx`

## 🛠️ Tech Stack
- **Frontend:** React.js (Vite), JavaScript, CSS, ESLint
- **Backend:** Node.js, Express.js (REST API architecture with MVC pattern)
- **Database:** Database configuration via `config/db.js` (e.g., MongoDB / SQL)

## 📁 Project Structure
```text
TrackExpense/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── dashboardController.js
│   │   ├── expenseController.js
│   │   ├── incomeController.js
│   │   └── userController.js
│   ├── middleware/
│   ├── models/
│   │   ├── expenseModel.js
│   │   ├── incomeModel.js
│   │   └── userModel.js
│   ├── routes/
│   ├── utils/
│   ├── expense_details.xlsx
│   ├── income_details.xlsx
│   ├── package.json
│   └── server.js
└── frontend/
    ├── public/
    ├── src/
    │   ├── assets/
    │   ├── components/
    │   ├── pages/
    │   ├── utils/
    │   ├── App.jsx
    │   ├── index.css
    │   └── main.jsx
    ├── index.html
    ├── package.json
    └── vite.config.js
