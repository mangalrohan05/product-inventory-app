# Product Inventory App 📦

> Full-stack product inventory management — React + Vite + Tailwind frontend, Express + MariaDB + Sequelize backend, JWT authentication.

[![React](https://img.shields.io/badge/React-Vite-blue?logo=react)](https://react.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-teal?logo=tailwindcss)](https://tailwindcss.com)
[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen)](https://product-inventory-app-eta.vercel.app)

🚀 **[Live Demo](https://product-inventory-app-eta.vercel.app)**

## Features

- **Full CRUD** — create, read, update, delete products and orders
- **JWT Auth** — secure login; protected API routes; react-hot-toast feedback
- **Role-based UI** — different views for admin vs. standard users
- **MariaDB + Sequelize** — relational data models with foreign-key associations
- **Responsive UI** — Tailwind CSS with mobile-first design

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS, React Router, Axios |
| Backend | Node.js, Express.js |
| ORM | Sequelize |
| Database | MariaDB |
| Auth | JWT (jsonwebtoken, bcrypt) |

## Setup

```bash
git clone https://github.com/mangalrohan05/product-inventory-app
cd product-inventory-app

# Backend
cd beckend && npm install
# Create .env: DB_HOST, DB_USER, DB_PASS, DB_NAME, JWT_SECRET
node index.js

# Frontend (new terminal)
cd ../frontend && npm install && npm run dev
```