# Product Inventory App

Full-stack inventory and order management platform built with **React 19 + Vite + Tailwind CSS** on the frontend and an **Express 5 + Sequelize ORM + MariaDB** REST API on the backend with **JWT** authentication and role-based access control.

## Features

- **Role-Based Inventory & Orders:** Admin routes for product creation/management (`AdminProductList`, `AddProduct`, `AllOrders`) separated from user browsing and order placement (`Dashboard`, `MyOrders`).
- **JWT Authentication:** Password hashing (`bcrypt`) and signed bearer tokens guarding protected API endpoints (`beckend/middleware/auth.js`).
- **Relational Persistence:** MariaDB schema managed with Sequelize (`User`, `Product`, `Orders`, `OrderItems` many-to-many join model) initialized automatically on startup via `sequelize.sync({ alter: true })`.

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Frontend (`frontend/`) | React `19`, Vite `7`, Tailwind CSS `4`, React Router `7`, Axios, `react-hot-toast` |
| Backend (`beckend/`) | Node.js, Express `5`, Sequelize `6`, `mariadb`, `jsonwebtoken`, `bcrypt` |

## Setup and Running Locally

### 1. Clone & Install Backend
```bash
git clone https://github.com/mangalrohan05/product-inventory-app.git
cd product-inventory-app/beckend
npm install
```

### 2. Configure `beckend/.env`
Create a `beckend/.env` file matching the exact variable names read by `config/db.js`, `controllers/userController.js`, and `middleware/auth.js`:

```env
PORT=5000
db_host=localhost
db_port=3306
db_name=inventory_db
db_user=root
db_pass=your_mariadb_password
jwt_secret=your_random_secret_key
JWT_SECRET=your_random_secret_key
```

> Make sure a MariaDB instance with database `inventory_db` is running before starting the API server, and set `PORT=5000` so it matches `frontend/src/api.js` (`http://localhost:5000/api`).

Start the backend server:
```bash
node index.js
```

### 3. Install & Start Frontend (New Terminal)
```bash
cd ../frontend
npm install
npm run dev
```

The Vite dev server runs at [http://localhost:5173](http://localhost:5173).

## Project Structure

```text
product-inventory-app/
├── beckend/
│   ├── config/db.js             # Sequelize MariaDB connection
│   ├── controllers/             # Auth, product, and order handlers
│   ├── middleware/auth.js       # JWT bearer token verification
│   ├── models/                  # User, Product, Orders & OrderItems associations
│   ├── routes/                  # /api/auth, /api/products, /api/orders routers
│   ├── index.js                 # Express entrypoint
│   └── package.json
└── frontend/
    ├── src/
    │   ├── api.js               # Axios instance (http://localhost:5000/api)
    │   ├── components/          # Navbar, PrivateRoute, AdminRoute, ProductCard, OrderCard
    │   ├── hooks/useAuth.jsx    # Client auth & role state hook
    │   └── pages/               # Login, Register, Dashboard, MyOrders, Admin pages
    └── package.json
```
