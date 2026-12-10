# FoodFlow

A full-stack food ordering platform built with the MERN stack. Users can browse restaurants, manage a persistent cart, pay securely through Razorpay, track their orders and leave reviews.

## Features

- **Authentication**: JWT-based signup and login with hashed passwords and persistent sessions
- **Restaurant discovery**: Browse restaurants across cuisines with menus and ratings
- **Smart cart**: Cart persists across the guest to logged-in transition, with real-time totals
- **Protected checkout**: Only authenticated users can place orders
- **Online payments**: Razorpay integration (cards, UPI, netbanking) with server-side signature verification
- **Order history**: View past orders and their status
- **Reviews and ratings**: Star ratings and written reviews for restaurants

## Tech Stack

| Layer     | Technology                                      |
|-----------|-------------------------------------------------|
| Frontend  | React (Vite), Tailwind CSS, React Context API   |
| Backend   | Node.js, Express.js (REST API)                  |
| Database  | MongoDB Atlas with Mongoose ODM                 |
| Auth      | JSON Web Tokens (JWT)                           |
| Payments  | Razorpay                                        |

## Project Structure

```
FoodFlow/
├── client/              # React frontend
│   └── src/
│       ├── components/
│       ├── context/
│       ├── pages/
│       └── config.js
└── server/              # Express backend
    ├── middleware/
    ├── models/
    ├── routes/
    ├── seed.js
    └── index.js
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

### 2. Backend setup

```bash
cd server
npm install
cp .env.example .env
```

Fill in `server/.env`:

```
PORT=5001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

Seed the database and start the server:

```bash
node seed.js
npm run dev
```

### 3. Frontend setup

```bash
cd client
npm install
cp .env.example .env
npm run dev
```

The app runs at `http://localhost:5173`.

## Environment Variables

| Variable              | Location | Description                          |
|-----------------------|----------|--------------------------------------|
| `PORT`                | server   | API port (default 5000)              |
| `MONGO_URI`           | server   | MongoDB connection string            |
| `JWT_SECRET`          | server   | Secret used to sign JWTs             |
| `RAZORPAY_KEY_ID`     | server   | Razorpay API key id                  |
| `RAZORPAY_KEY_SECRET` | server   | Razorpay API key secret              |
| `VITE_API_URL`        | client   | Base URL of the backend API          |

## Testing Payments

With Razorpay test keys, use UPI id `success@razorpay`, or the card `4111 1111 1111 1111` with any future expiry, any CVV and any OTP.

## Author

**Himanshu Raj**
[GitHub](https://github.com/Himanshu1425) · [LinkedIn](https://www.linkedin.com/in/himanshu-raj2002)
