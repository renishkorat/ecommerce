# 🛒 ShopEase – Modern E-commerce Website

A modern, responsive E-commerce website built using **React.js, Tailwind CSS, and JSON Server**. ShopEase provides a smooth online shopping experience with product browsing, cart management, wishlist, user authentication, checkout, and a separate admin dashboard.

## 🌐 Live Demo

**Live Website:** https://ecommerce-gules-nu-73.vercel.app/
## ✨ Features

### 👤 User Features

- User Registration and Login
- Browse and search products
- View product details
- Filter products by category and price
- Add products to cart
- Update cart item quantities
- Add and remove wishlist products
- Checkout and place orders
- View order history
- Manage user profile
- Responsive design for mobile, tablet, and desktop

### 🔐 Admin Features

- Separate Admin Login
- Admin Dashboard
- View dashboard statistics
- Add, edit, and delete products
- Manage orders
- Manage users
- Separate Admin Panel

## 🛠️ Technologies Used

- React.js
- Vite
- JavaScript (ES6+)
- Tailwind CSS
- React Router DOM
- Axios
- JSON Server
- Context API
- React Icons
- HTML5
- CSS3

## 📂 Complete Project Folder Structure

```text
ShopEase/
│
├── public/
│   ├── favicon.ico
│   └── images/
│
├── src/
│   │
│   ├── assets/
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   ├── ProductCard.jsx
│   │   ├── Loader.jsx
│   │   └── ProtectedRoute.jsx
│   │
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   ├── CartContext.jsx
│   │   └── WishlistContext.jsx
│   │
│   ├── layouts/
│   │   ├── MainLayout.jsx
│   │   └── AdminLayout.jsx
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Products.jsx
│   │   ├── ProductDetails.jsx
│   │   ├── Categories.jsx
│   │   ├── Cart.jsx
│   │   ├── Wishlist.jsx
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── Checkout.jsx
│   │   ├── MyOrders.jsx
│   │   ├── Profile.jsx
│   │   │
│   │   └── admin/
│   │       ├── AdminLogin.jsx
│   │       ├── Dashboard.jsx
│   │       ├── ManageProducts.jsx
│   │       ├── ManageOrders.jsx
│   │       └── ManageUsers.jsx
│   │
│   ├── routes/
│   │   └── AppRoutes.jsx
│   │
│   ├── services/
│   │   └── api.js
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── db.json
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone Repository

```bash
git clone YOUR_ GITHUB_REPOSITORY_URL
```

### 2. Open Project Folder

```bash
cd ShopEase
```

### 3. Install Dependencies

```bash
npm install
npm install json server
```

### 4. Start JSON Server

```bash
npx json-server --watch db.json --port 5000
```

### 5. Start React Development Server

Open another terminal and run:

```bash
npm run dev
npm run server
```

Open your browser:

```text
http://localhost:5173
```

## 🔗 Application Routes

| Page            | Route             |
| --------------- | ----------------- |
| Home            | `/`               |
| Products        | `/products`       |
| Product Details | `/product/:id`    |
| Categories      | `/categories`     |
| Cart            | `/cart`           |
| Wishlist        | `/wishlist`       |
| Login           | `/login`          |
| Register        | `/register`       |
| Checkout        | `/checkout`       |
| My Orders       | `/orders`         |
| Profile         | `/profile`        |
| Admin Login     | `/admin-login`    |
| Admin Dashboard | `/admin`          |
| Manage Products | `/admin/products` |
| Manage Orders   | `/admin/orders`   |
| Manage Users    | `/admin/users`    |

## 🔌 JSON Server API Endpoints

| Method | Endpoint        | Description        |
| ------ | --------------- | ------------------ |
| GET    | `/products`     | Get all products   |
| POST   | `/products`     | Add product        |
| PUT    | `/products/:id` | Update product     |
| DELETE | `/products/:id` | Delete product     |
| GET    | `/categories`   | Get categories     |
| GET    | `/users`        | Get users          |
| GET    | `/orders`       | Get orders         |
| GET    | `/cart`         | Get cart items     |
| GET    | `/wishlist`     | Get wishlist items |

## 🔑 Demo Credentials

### Demo User

```text
Email: user@gmail.com
Password: user123
```

### Demo Admin

```text
Email: admin@gmail.com
Password: admin123
```