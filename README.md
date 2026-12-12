# Real-Time Chat Application (MERN)

A full-stack **real-time chat application** built with the **MERN** stack (MongoDB, Express, React, Node.js) and **Socket.IO**. Users sign up, see who's online, search contacts and exchange messages instantly.

🌐 **Live demo:** https://chatapplication-deployed-mern-4l41.onrender.com

## Features

- **Authentication:** sign up, sign in and log out with JWT; passwords hashed with bcrypt
- **Real-time messaging** with Socket.IO
- **Online / offline status** for every user
- **Contact list** with live search by name
- **Conversations:** messages are stored per conversation in MongoDB, and chat history loads when you open a chat
- Toast notifications and a responsive Tailwind CSS UI
- **Production-ready setup:** Express serves the built React app when `NODE_ENV=production`

## Tech Stack

| Part | Technology |
|------|------------|
| Frontend | React 19, Vite, Tailwind CSS 4, Zustand, React Router 7, socket.io-client, React Toastify, Lucide/React Icons |
| Backend | Node.js, Express, Socket.IO |
| Database | MongoDB Atlas + Mongoose |
| Auth | JWT, bcrypt |
| Deployment | Render |

## Project Structure

```
backend/
├── app.js                 # Express app, routes, static hosting in production
├── Socketio/
│   └── server.js          # HTTP + Socket.IO server, online-user tracking
├── jwt/
│   └── generatejwttoken.js
├── moddleware/
│   └── usertoken.js       # JWT auth middleware
├── model/                 # User, Conversation, Message schemas
├── routes/
│   ├── auth.js            # signup, signin, logout
│   ├── user_basic.js      # all users
│   └── sending_messages.js# send and fetch messages
└── frontend/              # React (Vite) client
    └── src/
        ├── context/       # Socket context and message hooks
        ├── pages/         # login, signup, chat home, sidebar, chat window
        └── statemanagent/ # Zustand store (selected conversation)
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/signup` | Register a new user |
| POST | `/auth/singin` | Log in and receive a JWT |
| GET | `/auth/logout` | Log out |
| GET | `/users/alluser` | List all users (protected) |
| POST | `/message/send/:id` | Send a message to user `:id` (protected) |
| GET | `/message/allmessage/:id` | Get the conversation with user `:id` (protected) |

### Socket.IO Events

| Event | Description |
|-------|-------------|
| `getOnlineuser` | Broadcasts the list of online user IDs |
| `newMessage` | Delivers a new message to the receiver in real time |

## Getting Started

### Prerequisites

- Node.js 18+
- A MongoDB Atlas cluster (or local MongoDB)

### 1. Clone

```bash
git clone https://github.com/Al-Amin14/ChatApplication-deployed-_mern.git
cd ChatApplication-deployed-_mern/backend
```

### 2. Environment variables

Copy `backend/.env.example` to `backend/.env` and fill in your values:

```env
MONGO_URL_AT=your_mongodb_connection_string
jwt_secreat=your_jwt_secret
NODE_ENV=development
```

### 3. Install and run the backend

```bash
npm install
npm start
```

The server runs on `http://localhost:3000`.

### 4. Run the frontend (development)

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

> **Local development:** the Socket.IO URL (`src/context/socketcontent.jsx`) and the server's CORS origin (`Socketio/server.js`) point to the Render deployment. Change both to your local URLs (`http://localhost:3000` and `http://localhost:5173`) when running locally.

## Deployment (Render)

From the `backend` folder:

```bash
npm run build     # installs and builds the React frontend into frontend/dist
npm start
```

Set `NODE_ENV=production` so Express serves `frontend/dist`.
