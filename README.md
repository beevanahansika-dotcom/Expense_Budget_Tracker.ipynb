Personal Expense & Monthly Budget Tracker

A Python-based personal expense management system that helps users track monthly expenses, set budgets, monitor spending, and identify when their spending reaches or exceeds the monthly budget.

📌 Project Overview

The Personal Expense & Monthly Budget Tracker is a console-based application developed using Python, SQLite, and Pandas.

The application allows users to maintain their expenses in a structured SQLite database, set a monthly budget, calculate total spending, monitor the remaining balance, and receive warnings when spending reaches 80% of the budget or exceeds the allocated budget.

🚀 Features

- Set and update monthly budgets
- Add daily expenses
- View monthly expense history
- Automatically calculate total expenses
- Calculate remaining budget balance
- Display budget utilization percentage
- ⚠️ Warning when 80% or more of the budget is used
- 🚨 Alert when the monthly budget is exceeded
- View category-wise spending
- Delete expense records
- Export monthly expenses to CSV
- Persistent data storage using SQLite
- Input validation for budget and expense amounts

🛠️ Technologies Used

- Python 3
- SQLite
- Pandas
- Google Colab / Jupyter Notebook

🗄️ Database Structure

The application uses SQLite for persistent data storage.

Budgets Table

Stores monthly budget information:

- Month
- Year
- Budget Amount

Expenses Table

Stores individual expense records:

- Expense ID
- Expense Date
- Category
- Description
- Amount

📊 Budget Monitoring

The system automatically calculates the percentage of the budget that has been used.

Spending Status

Budget Usage| Status
Below 80%| Within Budget
80% – 100%| Warning
Above 100%| Budget Exceeded

For example, if the monthly budget is ₹10,000 and expenses reach ₹8,500, the application displays a warning.

If expenses reach ₹11,000, the application identifies that the budget has been exceeded and displays the excess amount.

📂 Expense Categories

Users can record expenses under categories such as:

- Food
- Travel
- Shopping
- Education
- Bills
- Entertainment
- Health
- Other

📈 Category-wise Analysis

The application uses Pandas to aggregate expenses by category and identify where the user's money is being spent.

Example:

Food           ₹3,500
Travel         ₹2,000
Shopping       ₹1,500
Bills          ₹2,500
----------------------
Total          ₹9,500

📤 CSV Export

Users can export the selected month's expense records into a CSV file for further analysis or record keeping.

▶️ How to Run

Google Colab

1. Open the project notebook in Google Colab.
2. Run the main Python cell.
3. Select the required month and year.
4. Set the monthly budget.
5. Use the menu to add and manage expenses.

Local Python Environment

Install the required libraries:

pip install pandas

SQLite is included with standard Python installations.

Run the Python program:

python app.py

💡 Example Workflow

Set Monthly Budget
        ↓
Add Expenses
        ↓
Calculate Total Spending
        ↓
Calculate Remaining Balance
        ↓
Check Budget Usage
        ↓
Generate Warning / Exceeded Alert
        ↓
View Category-wise Spending
        ↓
Export Data to CSV

🎯 Learning Outcomes

Through this project, the following concepts were implemented:

- Python programming
- Functions and modular programming
- SQLite database operations
- CRUD operations
- SQL queries
- Data validation
- Exception handling
- Data aggregation using Pandas
- CSV file handling
- Basic financial analysis

🔮 Future Enhancements

The project can be further enhanced by adding:

- Interactive graphical dashboard
- Expense charts and visualizations
- Login and user authentication
- Multiple-user support
- Recurring expense tracking
- Monthly spending trends
- Budget recommendations
- Email or mobile notifications
- Cloud database integration

👩‍💻 Author

Beevana Hansika

B.Tech – Computer Science and Engineering

📄 License

This project is created for educational and portfolio purposes.
