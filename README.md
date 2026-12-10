<div align="center">

# 🍔 FoodFlow

**A full-stack food ordering platform with secure authentication and Razorpay payments.**

![React](https://img.shields.io/badge/React-Vite-61DAFB?style=flat-square&logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=white)

[Features](#features) · [Architecture](#architecture) · [Tech Stack](#tech-stack) · [Getting Started](#getting-started) · [Security](#security) · [Author](#author)

</div>

---

## Overview

FoodFlow lets users discover restaurants, build a cart, check out securely and track their orders. The React client talks to a REST API built on Express and MongoDB, with JWT-based authentication and Razorpay handling online payments end to end.

## Features

| Area | What it does |
|------|--------------|
| **Authentication** | Signup and login with hashed passwords, JWT sessions and persistent login |
| **Restaurant discovery** | Browse restaurants across cuisines with menus, ratings and imagery |
| **Smart cart** | Cart state survives the guest to logged-in transition, with live totals |
| **Protected checkout** | Only authenticated users can place an order |
| **Online payments** | Razorpay checkout (UPI, cards, netbanking, wallets) with server-side signature verification |
| **Order history** | Users can review all their past orders |
| **Reviews and ratings** | Star ratings and written reviews for restaurants |

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React (Vite), Tailwind CSS, React Context API |
| Backend | Node.js, Express.js (REST API) |
| Database | MongoDB Atlas, Mongoose ODM |
| Authentication | JSON Web Tokens (JWT) |
| Payments | Razorpay |

## Architecture

```mermaid
flowchart LR
    A["React Client<br/>Vite + Tailwind"] -->|REST / JSON| B["Express API"]
    B -->|Mongoose| C[("MongoDB Atlas")]
    B -->|Create order, verify signature| D["Razorpay"]
    A -->|Checkout widget| D
```

### Payment flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant S as Server
    participant R as Razorpay

    U->>C: Proceed to checkout
    C->>S: Create order (authenticated)
    S->>R: Create Razorpay order
    R-->>S: Order id
    S-->>C: Order id and public key
    C->>R: Open checkout and pay
    R-->>C: Payment id and signature
    C->>S: Verify payment
    S->>S: Validate HMAC SHA-256 signature
    S-->>C: Payment confirmed
```

## API Reference

Base path: `/api`. Routes marked **Yes** need an `Authorization` token (JWT) from login.

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/auth/register` | No | Create a new account |
| `POST` | `/auth/login` | No | Log in and receive a JWT |
| `GET` | `/auth/user` | Yes | Get the logged-in user's profile |
| `GET` | `/restaurants` | No | List all restaurants |
| `GET` | `/restaurants/:id` | No | Get a restaurant with its menu |
| `POST` | `/restaurants` | Yes | Add a restaurant |
| `GET` | `/orders` | Yes | List the user's orders |
| `POST` | `/orders` | Yes | Place an order and create the Razorpay order |
| `POST` | `/orders/verify` | Yes | Verify the Razorpay payment signature |
| `PUT` | `/orders/:id/status` | Yes | Update an order's status |
| `POST` | `/reviews` | Yes | Submit a rating and review |
| `GET` | `/reviews/:restaurantId` | No | Get reviews for a restaurant |

## Project Structure

```
FoodFlow/
├── client/                  # React frontend
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   ├── context/         # Global state (auth, cart)
│   │   ├── pages/           # Route-level pages
│   │   └── config.js        # API base URL
│   └── tailwind.config.js
└── server/                  # Express backend
    ├── middleware/          # JWT auth middleware
    ├── models/              # Mongoose schemas
    ├── routes/              # auth, restaurants, orders
    ├── seed.js              # Database seeding script
    └── index.js             # Server entry point
```

## Getting Started

### Prerequisites

- Node.js 18 or higher
- A MongoDB Atlas cluster (or a local MongoDB instance)
- A Razorpay account (test mode keys are enough)

### 1. Clone the repository

```bash
git clone https://github.com/Himanshu1425/FoodFlow.git
cd FoodFlow
```

### 2. Set up the backend

```bash
cd server
npm install
cp .env.example .env
```

Fill in `server/.env` (see [Environment Variables](#environment-variables)), then seed the database and start the API:

```bash
node seed.js
npm run dev
```

### 3. Set up the frontend

```bash
cd client
npm install
cp .env.example .env
npm run dev
```

The app is now available at `http://localhost:5173`.

> **macOS note:** port 5000 is used by AirPlay Receiver on recent macOS versions. The examples use port `5001` for the API for that reason.

### 4. Test a payment

With Razorpay test keys, use any of the following at checkout:

| Method | Details |
|--------|---------|
| UPI | `success@razorpay` |
| Card | `4111 1111 1111 1111`, any future expiry, any CVV, any OTP |

## Environment Variables

**Server** (`server/.env`)

| Variable | Description |
|----------|-------------|
| `PORT` | Port the API listens on |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign and verify JWTs |
| `RAZORPAY_KEY_ID` | Razorpay API key id |
| `RAZORPAY_KEY_SECRET` | Razorpay API key secret |

**Client** (`client/.env`)

| Variable | Description |
|----------|-------------|
| `VITE_API_URL` | Base URL of the backend API |

## Security

- Passwords are hashed before they are stored
- Protected routes are guarded by JWT verification middleware
- Razorpay payments are verified on the server with an HMAC SHA-256 signature check, never trusted from the client
- All secrets live in environment variables, and `.env` files are excluded from version control

## Roadmap

- [ ] Razorpay webhooks for payment reconciliation
- [ ] Admin dashboard for restaurants and orders
- [ ] Live order status tracking
- [ ] Automated tests and CI pipeline
- [ ] Docker setup

## Author

**Himanshu Raj**

[![GitHub](https://img.shields.io/badge/GitHub-Himanshu1425-181717?style=flat-square&logo=github)](https://github.com/Himanshu1425)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-himanshu--raj2002-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/himanshu-raj2002)
