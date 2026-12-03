# 🏆 The Winning Habits

The **Winning Habit App** is a productivity-focused web application designed to help users **form and sustain positive habits** with a gamified approach.

**🌐 Live App:** [https://winninghabits.app](https://winninghabits.app)
**Source Code:** [https://github.com/rajibul-dev/winning-habits](https://github.com/rajibul-dev/winning-habits)

---

## Usage

Visit [https://winninghabits.app](https://winninghabits.app), make and account and create what you want to make a habit of. The app uses a **progressive streak-based system** to gamify habit tracking.

Each day you complete your habit and it adds to the points:

- Day 1 = 1 point
- Day 2 = 1 + 2 = 3 points
- Day 3 = 3 + 3 = 6 points
- ...and so on.

> **1000 points is the ultimate milestone goal!**

You don't have to visit the app everyday to keep the streak, you can always edit the calendar of the habit and add yeses to the days you did the habit. This makes this app flexible and not another commitment, you can forget it for days, or check weekly and update.
The app encourages recovery too: You can always restart and keep building!

---

## Run locally

### Prerequisites

- Node.js and npm
- MongoDB database
- Firebase project (for Google authentication)
- Resend account (for email functionality)
- Cloudinary account (for cloud storage)

### Configuration

1. Clone the repository.
2. Create `.env` files using the provided examples:
   - `backend/.env.example` → `backend/.env`
   - `frontend/.env.example` → `frontend/.env`
3. Fill in the required environment variables in both files.

### Install dependencies

From the project root:

```bash
npm run build
```

This installs the backend and frontend dependencies and builds the frontend.

### Run the application

```bash
npm start
```

Open [http://localhost:5000](http://localhost:5000).

### Development

For backend development, run:

```bash
npm run dev
```

In a separate terminal, start the Vite development server:

```bash
npm run dev:frontend
```

Open [http://localhost:5173](http://localhost:5173).

---

## Architecture

### Backend

The Express backend follows a route → middleware → controller → model structure.

- **Routes:** Define API endpoints and attach middleware.
- **Middleware:** Handle authentication, authorization and error handling.
- **Controllers:** Process requests and perform application operations.
- **Models:** Define MongoDB schemas and encapsulate model-level behaviour.
- **Utils:** Shared functionality such as JWT handling, permissions, timezone utilities and email delivery.

### Frontend

The React application is organised around pages and features.

- **Pages:** Define application routes and compose the corresponding views.
- **Features:** Contain domain-specific components, hooks and state logic.
- **API:** Centralises HTTP requests through a shared Axios client.
- **UI:** Contains reusable interface components.
- **Hooks and Context:** Provide shared functionality and application-level state.

The frontend communicates with the backend through the shared API client, configured using `VITE_API_BASE_URL`, with `/api/v1` as the API prefix.

---

## Tech Stack

- **Frontend:** Vite + React, Styled Components
- **Backend Server:** Node.js, Express.js, Mongoose ODM
- **Database:** MongoDB Atlas
- **Cloud Storage:** Cloudinary
- **Authentication:** JWT, Google OAuth
- **Deployment:** Railway (free credit of $1/month), MongoDB Atlas
