<<<<<<< HEAD
# GoaShore

GoaShore is a full-stack beach cleanup coordination app built with React on the frontend and Node.js/Express with MongoDB on the backend. It helps volunteers discover Goa beaches, schedule cleanup events, upload progress photos, and track cleanup statistics.

## Features

- User authentication with registration and login
- Interactive dashboard showing beaches, cleanup events, stats, and leaderboard
- Create and manage beach cleanup events
- Upload photos for cleanup events via Cloudinary
- Track progress for volunteers and trash collected
- Secure REST API with rate limiting and CORS configuration
- Seeded Goa beach locations for fast bootstrapping

## Repository structure

```text
GoaShore/
├── backend/            # Node/Express API server
│   ├── package.json
│   ├── server.js
│   └── uploads/        # local uploads directory
├── frontend/           # React application
│   ├── package.json
│   └── src/
│       └── components/
├── package.json        # root workspace package file
└── README.md
```

## Prerequisites

- Node.js 18+ and npm
- MongoDB database
- Cloudinary account for image uploads

## Backend setup

1. Open a terminal in `backend/`
2. Install dependencies:

```bash
cd backend
npm install
```

3. Create a `.env` file in `backend/` with the required values:

```env
MONGODB_URI=mongodb://localhost:27017/goashore
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
FRONTEND_URL=http://localhost:3000
```

4. Start the backend server:

```bash
npm run dev
```

The backend listens on `http://localhost:5000` by default.

## Frontend setup

1. Open a terminal in `frontend/`
2. Install dependencies:

```bash
cd frontend
npm install
```

3. Start the React application:

```bash
npm start
```

The frontend runs on `http://localhost:3000` and proxies API requests to the backend.

## Environment variables

The backend uses the following environment variables:

- `MONGODB_URI` - MongoDB connection string
- `JWT_SECRET` - Secret used to sign JWT access tokens
- `CLOUDINARY_CLOUD_NAME` - Cloudinary cloud name
- `CLOUDINARY_API_KEY` - Cloudinary API key
- `CLOUDINARY_API_SECRET` - Cloudinary API secret
- `FRONTEND_URL` - Optional frontend domain for CORS whitelist

The frontend can optionally use:

- `REACT_APP_API_URL` - Custom backend URL if not using proxy

## How it works

- `backend/server.js` defines REST endpoints for auth, beaches, cleanup events, uploads, and stats
- The backend stores users, beaches, cleanup events, and statistics in MongoDB
- `frontend/src/App.js` manages authentication, data fetching, page navigation, and toast notifications
- Components include `Dashboard`, `CreateEventPage`, `EventDetailPage`, `LoginPage`, `MapView`, and `StatsPanel`

## Running locally

1. Start backend in one terminal:

```bash
cd backend
npm run dev
```

2. Start frontend in another terminal:

```bash
cd frontend
npm start
```

3. Open `http://localhost:3000` in your browser

## Notes

- The app seeds sample Goa beach data automatically when the backend starts
- Image uploads are sent to Cloudinary and returned as secure URLs
- Backend API is protected with request rate limiting and JWT authentication

## Future improvements

- Add event RSVP and volunteer management
- Support multiple photos per cleanup event
- Add search and filter for beaches/events
- Deploy frontend and backend to production platforms

---

Enjoy building GoaShore! 🌊
=======
# 🌊 GoaShore — Beach Cleanup Impact Platform

> Clean Goa. Prove the impact.

GoaShore is a full-stack web platform that helps communities organize beach cleanups, track volunteer participation, and measure real environmental impact over time.

---

## 🚀 Live Demo

Frontend: https://goashore.vercel.app
Backend: https://your-backend.onrender.com

---

## 🎯 Problem Statement

Goa's beaches face increasing pollution due to tourism, fishing waste, and single-use plastics.
However, there is no centralized system to:

* Organize cleanup drives
* Track volunteer participation
* Measure cleanup impact
* Identify neglected beaches

---

## 💡 Solution

GoaShore provides a structured platform to:

* Organize cleanup events
* Track real volunteer participation
* Monitor beach health dynamically
* Show before vs after impact
* Generate insights for better decision-making

---

## 🔥 Key Features

### 🏖️ Beach-wise Cleanup History

* Filter events by beach
* View completed and upcoming cleanups
* Track long-term progress per location

---

### 📸 Before vs After Comparison

* Upload images before and after cleanup
* Visual proof of environmental impact

---

### 👥 Real Volunteer Tracking

* Users can join/leave events
* Tracks actual participants (not just numbers)

---

### 🧠 AI Cleanliness Detection

* Classifies beach condition based on waste collected
* Example: "Was Dirty" or "Lightly Used"

---

### 🏆 Leaderboard System

* Ranks top contributors
* Encourages community participation

---

### 📊 Insight Carousel

* Highlights:

  * Beaches needing attention
  * Most improved locations
  * Cleanup gaps

---

### 🗺️ Interactive Map

* Visualizes beaches and their status
* Helps users identify problem areas

---

## 🛠️ Tech Stack

### Frontend

* React.js
* CSS3
* Axios
* Leaflet (Maps)

---

### Backend

* Node.js
* Express.js

---

### Database

* MongoDB Atlas
* Mongoose

---

### Authentication

* JSON Web Tokens (JWT)
* bcrypt

---

### Image Storage

* Cloudinary

---

### Deployment

* Frontend: Vercel
* Backend: Render

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/goashore.git
cd goashore
```

---

### 2️⃣ Backend Setup

```bash
cd backend
npm install
```

Create `.env` file:

```env
MONGODB_URI=your_mongo_uri
JWT_SECRET=your_secret
CLOUD_NAME=your_cloudinary_name
API_KEY=your_api_key
API_SECRET=your_api_secret
PORT=5000
```

Run backend:

```bash
npm start
```

---

### 3️⃣ Frontend Setup

```bash
cd frontend
npm install
```

Create `.env`:

```env
REACT_APP_API_URL=http://localhost:5000
```

Run frontend:

```bash
npm start
```

---

## 🧠 Challenges & Solutions

* Image persistence fixed using Cloudinary instead of local storage
* Volunteer tracking redesigned using participants array
* Ownership logic added without breaking legacy data
* Stats system converted to real-time aggregation

---

## 📈 Future Improvements

* Real AI image-based cleanliness detection
* QR-based volunteer check-in
* Push notifications for cleanup events
* Mobile app version

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork and improve the project.

---

## 📜 License

This project is licensed under the MIT License.

---

## 💬 Final Note

GoaShore is not just an event platform —
it’s a system to **measure and prove environmental impact over time**.
>>>>>>> dac160be734fcf1161762d3632eb2071e6176982
