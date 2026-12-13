# Campus Lost & Found Web Portal

A full-stack MERN-based web application that provides a centralized digital platform for reporting, tracking, and recovering lost or found items within a college campus.

## Features
- 🔐 User authentication (JWT)
- 📋 Report lost/found items with photo, description, and location
- 🔍 Browse & search categorized item listings
- 📬 Notification system for potential matches
- 📱 Responsive design for all screen sizes

## Tech Stack
- **MongoDB** — Database
- **Express.js** — Backend framework
- **React.js** — Frontend UI
- **Node.js** — Runtime environment

## Project Structure
```
campus-lost-and-found/
├── backend/         # Express + Node.js API
│   ├── models/      # Mongoose schemas
│   ├── routes/      # API routes
│   ├── controllers/ # Business logic
│   └── middleware/  # Auth middleware
└── frontend/        # Vite + React app
    └── src/
        ├── components/
        ├── pages/
        ├── context/
        └── utils/
```

## Getting Started

### Prerequisites
- Node.js
- MongoDB (local or Atlas)

### Backend Setup
```bash
cd backend
cp .env.example .env   # fill in your values
npm install
npm run dev            # runs on http://localhost:5000
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev            # runs on http://localhost:5173
```

## Environment Variables (backend/.env)
```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/campus-lost-and-found
JWT_SECRET=your_jwt_secret_key_here
```

## Contributing
Pull requests are welcome!

## License
MIT
