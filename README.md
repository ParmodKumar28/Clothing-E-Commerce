# Shopper – Clothing E-Commerce

An online clothing store where customers browse men's, women's and kids' collections and save items to a cart. A separate **admin panel** is used to add and remove products.

Built with the MERN stack: MongoDB, Express, React and Node.js.

![Store home page](docs/screenshots/home.png)

## Features

**Store**
- Browse products by category: Men, Women and Kids
- See popular items and new collections on the home page
- View product details with the original and offer price
- Sign up and log in
- Add or remove cart items, with the cart saved to your account

**Admin panel**
- Add products with an image, category, price and offer price
- View all products and remove them

## Screenshots

| Shop by category | Product details |
| --- | --- |
| ![Women's collection](docs/screenshots/category.png) | ![Product details](docs/screenshots/product.png) |
| **Popular products** | **Cart** |
| ![Popular products](docs/screenshots/popular.png) | ![Cart](docs/screenshots/cart.png) |
| **Admin: add a product** | **Admin: product list** |
| ![Add a product](docs/screenshots/admin-add.png) | ![Product list](docs/screenshots/admin-list.png) |

## Tech Stack

| Area | Tools |
| --- | --- |
| Store | React (Create React App), React Router, Context API |
| Admin panel | React, Vite, React Router |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Login | JSON Web Tokens |
| Image upload | Multer |

## Getting Started

You need [Node.js](https://nodejs.org/) and a MongoDB database (local or [Atlas](https://www.mongodb.com/atlas)).

**1. Clone the project**

```bash
git clone https://github.com/ParmodKumar28/Clothing-E-Commerce.git
cd Clothing-E-Commerce
```

**2. Add the settings files**

Create these three `.env` files:

`backend/.env`

```env
DB_URL=mongodb://127.0.0.1:27017/clothing-store
HOST_DEV=http://localhost:4000
```

`frontend/.env`

```env
REACT_APP_API_URL_DEV=http://localhost:4000
```

`admin/.env`

```env
VITE_API_URL_DEV=http://localhost:4000
```

**3. Start each part in its own terminal, from the project folder**

Backend:

```bash
cd backend
npm install
node index.js
```

Store:

```bash
cd frontend
npm install
npm start
```

Admin panel:

```bash
cd admin
npm install
npm run dev
```

**4. Open the apps**

| App | Address |
| --- | --- |
| Store | http://localhost:3000 |
| Admin panel | http://localhost:5173/addproduct |
| Backend API | http://localhost:4000 |

The store is empty at first, so add a few products from the admin panel. Sample images are in `frontend/src/Components/Assets`.

## API Endpoints

Routes marked 🔒 need the user's login token in an `auth-token` header.

| Method | Route | What it does |
| --- | --- | --- |
| POST | `/signup` | Create an account |
| POST | `/login` | Log in |
| GET | `/allproducts` | Get all products |
| GET | `/newcollections` | Get the latest products |
| GET | `/popularinwomen` | Get popular women's products |
| POST | `/upload` | Upload a product image |
| POST | `/addproduct` | Add a product |
| POST | `/removeproduct` | Remove a product |
| POST | `/addtocart` 🔒 | Add an item to the cart |
| POST | `/removefromcart` 🔒 | Remove an item from the cart |
| POST | `/getcart` 🔒 | Get the saved cart |

## Project Structure

```text
Clothing-E-Commerce/
├── frontend/              # Store (React)
│   └── src/
│       ├── Components/    # Navbar, products, cart and more
│       ├── Context/       # Shared cart and product data
│       └── Pages/         # Shop, category, product, cart, login
├── admin/                 # Admin panel (React + Vite)
└── backend/
    ├── index.js           # API, database models and routes
    └── upload/images/     # Uploaded product images
```

## Good to Know

This is a learning project and is not ready for real customers. Checkout and payment are not built yet, the admin panel has no login, and passwords are stored as plain text, so please use only test details.

## Author

**Parmod Kumar** – [@ParmodKumar28](https://github.com/ParmodKumar28)
