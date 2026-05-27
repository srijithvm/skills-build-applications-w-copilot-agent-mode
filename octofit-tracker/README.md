# 🐙 OctoFit Tracker

A modern multi-tier fitness tracking application built with React 19, Vite, Node.js, Express, TypeScript, and MongoDB.

## Project Structure

```
octofit-tracker/
├── frontend/          # React 19 + Vite (Port 5173)
└── backend/           # Node.js + Express + TypeScript (Port 8000)
```

## Prerequisites

- Node.js (v18 or higher)
- MongoDB (running on port 27017)
- npm or yarn

## Setup Instructions

### Frontend Setup

```bash
cd octofit-tracker/frontend
npm install
npm run dev
```

The frontend will be available at `http://localhost:5173`

### Backend Setup

```bash
cd octofit-tracker/backend
npm install
npm run dev
```

The backend API will be available at `http://localhost:8000`

### MongoDB Setup

Ensure MongoDB is running on `mongodb://localhost:27017`

## Available Scripts

### Frontend

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

### Backend

- `npm run dev` - Start development server with hot reload
- `npm run build` - Compile TypeScript to JavaScript
- `npm run start` - Start production server

## API Endpoints

- `GET /api/health` - Health check endpoint

## Technology Stack

### Frontend
- React 19
- Vite
- JavaScript/JSX

### Backend
- Node.js
- Express
- TypeScript
- MongoDB
- Mongoose

## Ports

- Frontend: 5173
- Backend: 8000
- MongoDB: 27017

## Environment Variables

Backend `.env` file:
```
PORT=8000
MONGODB_URI=mongodb://localhost:27017/octofit-tracker
NODE_ENV=development
```

## License

ISC
