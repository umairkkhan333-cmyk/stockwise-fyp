StockWise – Grocery Wholesale Management System
Student: Muhammad Umair Haider (Roll No. 24-CIT-146)  
Institute: GCT Bhakkar | Session: 2024-27 | Program: DAE (CIT)
1. Project Overview
StockWise is a web-based system for grocery wholesale shops. Many wholesalers still track stock,
expiry dates and customer credit (udhaar) in registers. This causes expired stock, wrong
stock counts and forgotten payments. StockWise puts everything in one place.
Problem solved: stock loss from expiry, manual billing mistakes, untracked customer credit.
2. Features
Login with roles (Admin, Manager, Salesman) using JWT
Product management (category, unit, price, reorder level)
Batch and expiry tracking
Purchases from suppliers (creates stock batches)
Sales and invoices; stock sold by FEFO (First Expiry, First Out)
Customer ledger (credit/debit, payments received)
Dashboard: today's sales, receivables, low-stock list, expiring items, Chart.js monthly chart
Planned: invoice PDF, WhatsApp credit reminder, customer credit rating, smart reorder,
dead stock report, English/Urdu toggle
3. Tech Stack
HTML, CSS, JavaScript, Chart.js (frontend) · Node.js + Express (backend) · MySQL (database) ·
JWT + bcrypt (security)
4. How to Start the Project
Install Node.js and MySQL.
Clone and install:
```bash
   git clone <your-repo-url>
   cd stockwise
   npm install
   ```
Create the database: run `database/schema.sql` in MySQL  
(`mysql -u root -p < database/schema.sql`).
Copy `.env.example` to `.env` and put your MySQL password and a secret key.
Start the server: `npm start` (or `npm run dev`).
Open http://localhost:3000
Create the first user with `POST /api/auth/register`
(`{"name":"Admin","email":"admin@test.com","password":"1234","role":"admin"}`), then log in.
5. Folder Structure
```
stockwise/
├── server.js              # Entry point: starts Express, loads routes
├── package.json           # Dependencies and npm scripts
├── .env.example           # Template for environment settings
├── .gitignore             # Files Git must ignore (node\_modules, .env)
├── config/
│   └── db.js              # MySQL connection pool
├── database/
│   └── schema.sql         # All tables of the database
├── middleware/
│   └── auth.js            # Checks login token and user role
├── routes/                # URL endpoints (what URL calls what)
│   ├── auth.js  products.js  purchases.js
│   └── sales.js  customers.js  dashboard.js
├── controllers/           # Business logic
│   ├── authController.js      # register / login
│   ├── purchaseController.js  # purchase -> stock batches
│   └── saleController.js      # sale, FEFO, ledger, invoice
├── utils/
│   └── crud.js            # Reusable list/create/update/delete helper
├── public/                # Frontend served to the browser
│   ├── index.html         # Login page
│   ├── pages/             # dashboard.html, products.html
│   ├── css/style.css      # Styling
│   └── js/api.js          # fetch helper that sends the token
└── docs/                  # Project documents
```
6. Database Tables
users, products, suppliers, customers, purchases, batches, sales, sale_items, ledger
7. Main API Endpoints
Method	URL	Purpose
POST	/api/auth/login	Login
GET/POST	/api/products	List / add products
POST	/api/purchases	Record purchase (creates batches)
POST	/api/sales	Create sale (FEFO)
GET	/api/sales/:id	Invoice data
GET/POST	/api/customers	Customers
POST	/api/customers/:id/payment	Receive payment
GET	/api/dashboard	Dashboard data
License
MIT