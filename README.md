# Project : JWT Login & Profile API

A secure REST API built with **Node.js, Express.js and MongoDB** that demonstrates user registration, password hashing, JWT-based login, protected routes and token-blacklist logout. This project shows how modern authentication works behind the scenes.

---

## 📌 Project Description

The JWT Login & Profile API lets a user register, log in, view their own profile and log out. Passwords are hashed with **bcryptjs**, a signed **JSON Web Token** is issued on login, and a custom **middleware** protects private routes.

This project strengthens backend fundamentals through practical use of authentication, middleware, database models and REST API design.

---

## 🚀 How This Project is Made

### 🧱 Project Setup
- Node.js project initialised with `npm init`.
- Packages: `express`, `mongoose`, `bcryptjs`, `jsonwebtoken`, `dotenv`, `nodemon`.
- Secrets (database URI, JWT secret) are stored in a `.env` file and kept out of GitHub with `.gitignore`.

### 🗄️ Database Models
- `User` model: name, email (unique), password (hidden using `select: false`) and timestamps.
- `BlacklistedToken` model: stores logged-out tokens with a **TTL index** so MongoDB deletes them automatically after expiry.

### ⚙️ Backend Functionality
- Passwords are hashed with `bcrypt.hash()` (10 salt rounds) before saving.
- On login, `bcrypt.compare()` checks the password and `jwt.sign()` creates a token.
- The `auth` middleware reads the `Bearer` token, checks the blacklist, verifies the signature and attaches the user to `req.user`.
- Logout stores the token in the blacklist so it can no longer be used.

---

## ✨ Features

- User Registration with Validation
- Password Hashing using bcrypt
- Login with JWT Token Generation
- Protected Profile Route
- Auth Middleware for Token Verification
- Logout with Token Blacklist
- Duplicate Email Protection
- Clean JSON Responses with Proper HTTP Status Codes

---

## 🛠️ Technologies Used

- Node.js
- Express.js
- MongoDB & Mongoose
- JSON Web Token (JWT)
- bcryptjs
- dotenv
- Postman (API testing)

---

## 📚 Concepts Covered

- REST API Design
- Async / Await
- Middleware
- Password Hashing & Salting
- JWT Creation & Verification
- Bearer Token Authorization
- Environment Variables
- MongoDB TTL Index
- HTTP Status Codes

---

## ⚙️ How It Works

### 🔐 Register
- Validates name, email and password.
- Rejects duplicate emails with `409`.
- Hashes the password and saves the user.

### 🔑 Login
- Finds the user by email and compares the password.
- Returns a signed JWT valid for 1 day.

### 👤 Profile (Protected)
- Requires the header `Authorization: Bearer <token>`.
- Returns the logged-in user's data without the password.

### 🚪 Logout
- Saves the token in a blacklist collection.
- The middleware rejects that token on every later request, even before it expires.

---

## 🔌 API Endpoints

| Method | Endpoint        | Auth Required | Description                     |
|--------|-----------------|---------------|---------------------------------|
| GET    | `/`             | No            | Health check                    |
| POST   | `/api/register` | No            | Register a new user             |
| POST   | `/api/login`    | No            | Login and receive a JWT         |
| GET    | `/api/profile`  | Yes           | Get logged-in user profile      |
| POST   | `/api/logout`   | Yes           | Logout and blacklist the token  |

### Sample Request Bodies

**Register**
```json
{
  "name": "Rahul Shah",
  "email": "rahul@example.com",
  "password": "123456"
}
```

**Login**
```json
{
  "email": "rahul@example.com",
  "password": "123456"
}
```

---

## 📂 Project Structure

```text
practical-exam-api/
│
├── middleware/
│   └── auth.js
│
├── models/
│   ├── BlacklistedToken.js
│   └── User.js
│
├── output/              # Postman & database screenshots
│
├── .env                 # Not uploaded (ignored by Git)
├── .env.example
├── .gitignore
├── package.json
├── server.js
└── README.md
```

---

## ▶️ Run Locally

```bash
git clone <your-repo-url>
cd practical-exam-api
npm install
cp .env.example .env     # then fill in your own values
npm run dev
```

The server starts at `http://localhost:5000`.

---

## 📸 Screenshots

### Project Folder Structure
<img src="output/folder-structure.png" width="800" alt="Folder Structure">

### Server Running & MongoDB Connected
<img src="output/server-running.png" width="800" alt="Server Running">

### Register Success
<img src="output/register-success.png" width="800" alt="Register Success">

### Login Success (JWT Token)
<img src="output/login-success.png" width="800" alt="Login Success">

### Profile Success (Protected Route)
<img src="output/profile-success.png" width="800" alt="Profile Success">

### Logout Success
<img src="output/logout-success.png" width="800" alt="Logout Success">

### Profile After Logout (Token Rejected)
<img src="output/profile-after-logout.png" width="800" alt="Profile After Logout">

### Profile Without Token
<img src="output/profile-no-token.png" width="800" alt="Profile No Token">

### Login With Wrong Password
<img src="output/login-wrong-password.png" width="800" alt="Wrong Password">

### Duplicate Registration
<img src="output/duplicate-register.png" width="800" alt="Duplicate Register">

### Hashed Password in Database
<img src="output/db-hashed-password.png" width="800" alt="Hashed Password">

---

## 👨‍💻 Author

**Your Name**

GitHub: https://github.com/your-username

---

## ⭐ Thank you for visiting this repository!
