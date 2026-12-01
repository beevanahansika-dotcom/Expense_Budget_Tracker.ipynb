💰 Personal Expense & Monthly Budget Tracker

A Python-based personal expense management system that helps users track monthly expenses, set budgets, monitor spending, and identify when spending approaches or exceeds the monthly budget.

📌 Project Overview

The Personal Expense & Monthly Budget Tracker is a console-based application developed using Python, SQLite, and Pandas.

The application stores budget and expense information in a SQLite database and automatically calculates total expenses, remaining balance, budget utilization, and category-wise spending.

It also provides alerts when spending reaches 80% or more of the monthly budget and when the budget is exceeded.

✨ Key Features

- 💰 Set and update monthly budgets
- ➕ Add daily expenses
- 📋 View monthly expense history
- 🧮 Automatically calculate total expenses
- 💵 Calculate remaining budget balance
- 📊 Calculate budget utilization percentage
- ⚠️ Warning when 80% or more of the budget is used
- 🚨 Alert when the monthly budget is exceeded
- 🗂️ Category-wise expense analysis
- 🗑️ Delete expense records
- 📤 Export monthly expenses to CSV
- 🗄️ Persistent data storage using SQLite
- ✅ Input validation and exception handling

🛠️ Technologies Used

- Python 3
- SQLite
- Pandas
- Google Colab / Jupyter Notebook

🗄️ Database

The project uses SQLite for persistent data storage.

Budgets Table

Stores:

- Month
- Year
- Budget Amount

Expenses Table

Stores:

- Expense ID
- Expense Date
- Category
- Description
- Amount

🚦 Budget Monitoring

The application automatically calculates the percentage of the monthly budget that has been used.

Budget Usage| Status
Below 80%| ✅ Within Budget
80% – 100%| ⚠️ Warning
Above 100%| 🚨 Budget Exceeded

Example

If the monthly budget is ₹10,000:

- ₹6,000 spent → ✅ Within Budget
- ₹8,500 spent → ⚠️ Warning
- ₹11,000 spent → 🚨 Budget Exceeded

When the budget is exceeded, the application displays the amount by which the spending has exceeded the budget.

📊 Category-wise Expense Analysis

The application groups expenses by category and calculates total spending for each category.

Supported categories include:

- Food
- Travel
- Shopping
- Education
- Bills
- Entertainment
- Health
- Other

This helps users understand where most of their money is being spent.

📤 CSV Export

Monthly expense records can be exported to a CSV file for:

- Record keeping
- Further analysis
- Sharing
- Opening in Microsoft Excel or other spreadsheet applications

▶️ How to Run

Google Colab

1. Open "Expense_Budget_Tracker.ipynb" in Google Colab.
2. Run the notebook cells.
3. Enter the required month and year.
4. Set the monthly budget.
5. Use the menu to add, view, analyze, delete, and export expenses.

The SQLite database is automatically created when the notebook is executed.

Jupyter Notebook

The notebook can also be opened and executed using Jupyter Notebook or JupyterLab.

Install Pandas if required:

pip install pandas

SQLite is included with standard Python installations.

🔄 Project Workflow

Set Monthly Budget
        ↓
Add Expenses
        ↓
Store Data in SQLite
        ↓
Calculate Total Expenses
        ↓
Calculate Remaining Balance
        ↓
Calculate Budget Usage
        ↓
Generate Warning / Alert
        ↓
Analyze Category-wise Spending
        ↓
Export Data to CSV

🎯 Learning Outcomes

This project demonstrates practical implementation of:

- Python programming
- Functions and modular programming
- SQLite database management
- SQL queries
- CRUD operations
- Data validation
- Exception handling
- Data aggregation using Pandas
- CSV file handling
- Basic financial data analysis

🔮 Future Enhancements

- Interactive graphical dashboard
- Expense charts and visualizations
- User authentication
- Multiple-user support
- Recurring expense tracking
- Monthly spending trend analysis
- Budget recommendations
- Email or mobile notifications
- Cloud database integration

👩‍💻 Author

Beevana Hansika

B.Tech – Computer Science and Engineering

📄 License

This project is created for educational and portfolio purposes.
