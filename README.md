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