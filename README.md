# 🛒 Shopping Cart Project

A **Full-Stack Shopping Cart Application** built with modern web technologies and integrated with **Stripe Payment Gateway** for secure online payments.

## ✨ Features

* 🛍️ Browse products
* ➕ Add & remove items from cart
* 🛒 Update product quantities
* 💳 Secure Stripe payment integration
* ⚡ Fast and responsive UI
* 🔒 Environment variable support
* 📦 Separate Client & Server architecture

---

## 🚀 Tech Stack

### Frontend

* ⚛️ React.js
* 🎨 CSS / Tailwind CSS (if used)
* 🌐 Axios

### Backend

* 🟢 Node.js
* 🚂 Express.js

### Database

* 🍃 MongoDB

### Payment

* 💳 Stripe

---

## 📂 Project Structure

```text
shopping-cart/
│
├── client/        # Frontend
├── server/        # Backend
└── README.md
```
---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/shopping-cart.git
cd shopping-cart
```

### 2️⃣ Install Dependencies

#### Client

```bash
cd client
npm install
```

#### Server

```bash
cd ../server
npm install
```

---

## 🔑 Environment Variables

Create a `.env` file in both the **client** and **server** directories.

Example:

```env
# Server
PORT=5000
MONGO_URI=your_mongodb_connection_string
STRIPE_SECRET_KEY=your_stripe_secret_key

# Client
VITE_API_URL=http://localhost:5000
VITE_STRIPE_PUBLISHABLE_KEY=your_publishable_key
```

---

## ▶️ Run the Project

### Start Frontend

```bash
cd client
npm run dev
```

### Start Backend

```bash
cd server
npm run dev
```

---

## 📸 Screenshots

> Add your project screenshots here.

---

## 🤝 Contributing

Contributions are always welcome!

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push to GitHub

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**Ankit Sharma**

⭐ If you like this project, don't forget to **Star ⭐ the repository** on GitHub!
