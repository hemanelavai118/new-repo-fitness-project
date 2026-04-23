# 🏋️ Online Personalized Fitness Class Booking Platform

<div align="center">

![MERN Stack](https://img.shields.io/badge/Stack-MERN-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![Deployed on Netlify](https://img.shields.io/badge/Deployed-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)

**A full-stack MERN web application that connects users with expert fitness trainers for personalized class bookings.**

[Live Demo](https://fitness-booking-platform.netlify.app) • [API Documentation](#-api-documentation) • [Getting Started](#-getting-started)

</div>

---

## 📌 Overview

The **Online Personalized Fitness Class Booking Platform** enables users to:
- Discover and book personalized fitness classes
- View & manage all bookings from a rich **My Bookings** dashboard
- Make **secure payments** via an integrated payment gateway (Stripe + demo mode)
- Submit **feedback/reviews** directly from the My Bookings screen
- Receive **personalized class recommendations** based on their preferences
- Get **email notifications** for booking confirmations, cancellations, and reschedules

Trainers can:
- Manage their own class schedules
- View and respond to student reviews
- Track all bookings made for their classes

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔐 **User Authentication** | Secure JWT-based registration & login with role-based access (user/trainer) |
| 📅 **Class Scheduling** | Browse classes with full details: type, duration, intensity, trainer, date, time |
| 👤 **Trainer Profiles** | Detailed profiles with specialties, experience, and average ratings |
| 📋 **My Bookings Dashboard** | Rich booking cards with full details, status badges, booking ID, and transaction info |
| 💳 **Payment Gateway** | Integrated Stripe payment gateway with a demo/dummy mode for testing |
| ⭐ **Feedback System** | Submit star ratings and written reviews directly from the My Bookings screen |
| 🔄 **Booking Management** | Cancel or reschedule bookings with available alternatives |
| 🤖 **Recommendations** | AI-driven personalized class suggestions based on user preferences |
| 📧 **Email Notifications** | Automated emails for booking confirmation, cancellation, and reschedule |
| 🌐 **Responsive UI** | Clean, modern interface optimized for all screen sizes |

---

## 🛠️ Technology Stack

### Frontend
- **React.js** (v18) — Component-based UI framework
- **React Router DOM** — Client-side routing
- **Axios** — HTTP client for API communication
- **@stripe/react-stripe-js** — Stripe payment UI elements

### Backend
- **Node.js & Express.js** — RESTful API server
- **MongoDB** (via **Mongoose**) — NoSQL database for flexible data modeling
- **JSON Web Tokens (JWT)** — Stateless authentication
- **Bcrypt.js** — Secure password hashing
- **Stripe Node.js SDK** — Payment processing
- **Nodemailer** — Email notification service

### Deployment
- **Frontend** → Netlify (CI/CD via GitHub)
- **Backend** → Render (Serverless HTTP)
- **Database** → MongoDB Atlas (Cloud)

---

## 🚀 Getting Started

### Prerequisites

- Node.js v14 or higher
- npm or yarn
- MongoDB Atlas account (or local MongoDB)
- Stripe account (optional — app runs in demo mode without it)

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/nelavaihema/fitness-project.git
cd fitness-project
```

**2. Backend Setup**
```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` directory:
```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_strong_jwt_secret
STRIPE_SECRET_KEY=sk_test_your_stripe_key   # Optional: omit for demo mode
EMAIL_USER=your_email@gmail.com             # Optional: for email notifications
EMAIL_PASS=your_email_app_password
```

Start the backend server:
```bash
npm run dev
```

**3. Frontend Setup**
```bash
cd ../frontend
npm install
```

Create a `.env` file in the `frontend/` directory:
```env
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_STRIPE_PUBLIC_KEY=pk_test_your_stripe_publishable_key   # Optional
```

Start the frontend application:
```bash
npm start
```

The app will open at `http://localhost:3000`.

---

## 💳 Payment Gateway

The platform supports two payment modes:

| Mode | Behavior |
|---|---|
| **Demo / Test Mode** | When no Stripe key is configured, a dummy payment modal is shown with pre-filled test card details. Click "Pay Now" to simulate a successful payment. |
| **Live Stripe Mode** | When a valid `STRIPE_SECRET_KEY` (starting with `sk_`) is set in the backend `.env`, real Stripe payment intents are created and processed via `@stripe/react-stripe-js`. |

**Test card details (demo mode):**
- Card Number: `4242 4242 4242 4242`
- Expiry: `12/26`
- CVV: `123`

---

## ⭐ Feedback System

Users can submit feedback directly from the **My Bookings** screen:

1. Navigate to **My Bookings** from the navigation bar
2. Find a booking with status **Reserved (Paid)** or **Completed**
3. Click **"⭐ Give Feedback"** button
4. Select a star rating (1–5) and write your comment
5. Click **Submit Feedback**

Feedback is associated with the trainer and class, and appears in the class detail page's **Reviews** section.

---

## 📖 API Documentation

Base URL: `http://localhost:5000/api`

### Auth Endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/auth/register` | Register a new user or trainer | ❌ |
| POST | `/auth/login` | Login and receive JWT token | ❌ |
| GET | `/auth/profile` | Get current user's profile | ✅ |
| PUT | `/auth/profile` | Update user's profile | ✅ |

### Class Endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/classes` | Browse all available classes (with filters) | ❌ |
| GET | `/classes/:id` | Get a single class by ID | ❌ |
| GET | `/classes/my-classes` | Get trainer's own classes | ✅ Trainer |
| POST | `/classes` | Create a new class | ✅ Trainer |
| PUT | `/classes/:id` | Update an existing class | ✅ Trainer |
| DELETE | `/classes/:id` | Delete a class | ✅ Trainer |

### Booking Endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/bookings` | Create a new booking | ✅ |
| POST | `/bookings/confirm-payment` | Confirm payment for a booking | ✅ |
| GET | `/bookings/my-bookings` | Get all bookings for current user | ✅ |
| GET | `/bookings/trainer-bookings` | Get all bookings for current trainer | ✅ Trainer |
| PATCH | `/bookings/:bookingId/cancel` | Cancel a booking | ✅ |
| PATCH | `/bookings/:bookingId/reschedule` | Reschedule a booking | ✅ |

### Review Endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/reviews` | Submit a review/feedback | ✅ |
| GET | `/reviews/trainer/:trainerId` | Get all reviews for a trainer | ❌ |
| PUT | `/reviews/:id/reply` | Trainer replies to a review | ✅ Trainer |

### Trainer Endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/trainers` | List all trainers | ❌ |
| GET | `/trainers/:id` | Get a trainer by ID | ❌ |
| GET | `/trainers/profile` | Get current trainer's profile | ✅ Trainer |
| POST | `/trainers/profile` | Create a trainer profile | ✅ Trainer |
| PUT | `/trainers/profile` | Update trainer profile | ✅ Trainer |

### Recommendation Endpoint

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/recommendations` | Get personalized class recommendations | ✅ |

---

## 📁 Project Structure

```
fitness-project/
├── backend/                    # Express.js API server
│   └── src/
│       ├── config/             # Database configuration
│       ├── controllers/        # Route handler logic
│       ├── middlewares/        # Auth & validation middleware
│       ├── models/             # Mongoose data models
│       ├── routes/             # Express route definitions
│       └── utils/              # Email service, helpers
├── frontend/                   # React.js client app
│   └── src/
│       ├── components/         # Shared components (Navigation, etc.)
│       ├── context/            # React Context (AuthContext)
│       ├── pages/              # Route-level page components
│       ├── services/           # Axios API service layer
│       └── utils/              # Utility functions
├── netlify/                    # Netlify serverless function
├── netlify.toml                # Netlify deployment configuration
└── README.md
```

---

## 🌐 Deployment

The application is production-ready and deployed as follows:

- **Frontend**: Deployed on [Netlify](https://netlify.com) — connected via GitHub for automatic CI/CD on every push
- **Backend**: Deployed on [Render](https://render.com) — Node.js web service with environment variables configured in the dashboard
- **Database**: [MongoDB Atlas](https://www.mongodb.com/atlas) — Cloud-hosted cluster

See `netlify.toml` for build configuration and proxy settings.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is open-source and available under the [MIT License](LICENSE).

---

<div align="center">
Made with ❤️ using the MERN Stack
</div>
