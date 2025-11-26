Library Management Web Application

A complete CRUD-based library system built with Python, Flask, and SQLite — created as part of the Developer Hiring Test.
This application fulfills all required features including books & members management, book issue/return, rent fees, search, and Frappe API integration.

✅ Features

📘 Books Management
Add / Edit / Delete books
Maintain stock quantity
Search by book title or author

👤 Members Management
Add / Edit / Delete members
Track outstanding dues
Prevent issuing books if dues > ₹500

🔄 Transactions
Issue books
Return books
Auto rent calculation
Validations: stock check, due limit, already issued check

🌐 Frappe Library API Integration
Import books using Frappe API
Fetch multiple pages (20 books per page)
Supports parameters: title, authors, isbn, publisher, page
Insert imported books into database

🧱 Tech Stack
Backend: Python, Flask
Database: SQLite
Frontend: HTML, CSS, Bootstrap
External API: Frappe Library API
Tools: VS Code

📁 Project Structure
/project
│── app.py
│── models.py
│── forms.py
│── config.py
│── library.db
│── requirements.txt
│
├── templates/
│   ├── index.html
│   ├── books.html
│   ├── members.html
│   ├── transactions.html
│   ├── issue_book.html
│   ├── return_book.html
│   └── import_books.html
│
└── static/
    └── styles.css

⚙️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/DhanishS123/library-management-system.git
cd library-management-system

2️⃣ Create Virtual Environment
python -m venv venv

Activate (Windows):
venv\Scripts\activate

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Run the Application
python app.py

🧪 Core Workflows
📗 Issue a Book
Select member
Select book
Validate stock
Validate outstanding dues
Create issue transaction

📕 Return a Book
Calculate rent fee
Update dues
Update stock
Close transaction

🌐 Import Books
Select number of books to import
Provide optional filters
Fetch paginated data (20 per call)
Insert into Books table

🚀 Future Enhancements

Admin login
Report export (Excel/PDF)
Search + filters for all tables
Pagination

Deployment on PythonAnywhere / Render

Switch SQLite → Postgres/MySQL
