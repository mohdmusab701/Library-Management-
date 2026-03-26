# Library Management System


A full-stack MERN (MongoDB, Express, React, Node.js) Library Management System.

## Features
- **Role-Based Access Control**: Admin, Librarian, Member.
- **Authentication**: JWT-based auth with secure password hashing.
- **Book Management**: Add, View, Search, Filter books.
- **Transaction Management**: Issue (Admin enters Username) and Return books with fine calculation.
- **User Management**: Admin can view all users.
- **Dashboard**: Role-specific dashboards.

## Prerequisites
- Node.js installed.
- MongoDB installed and running locally.

## Setup Instructions

### Backend (Server)
1. Navigate to the `server` directory:
   ```bash
   cd server
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file based on `.env.example`:
   ```bash
   cp .env.example .env
   # Update MONGO_URI if needed
   ```
4. Start the server:
   ```bash
   npm run dev
   ```
   Server will run on `http://localhost:5000`.

### Frontend (Client)
1. Navigate to the `client` directory:
   ```bash
   cd client
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file (optional, defaults to localhost:5000):
   ```bash
   cp .env.example .env
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
   Client will run on `http://localhost:5173`.
