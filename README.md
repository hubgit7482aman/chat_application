# Real-Time Chat Application

A MERN-stack messaging application with persistent conversations and real-time communication using Socket.IO. Built to explore the interaction between REST APIs, WebSocket connections and authenticated user sessions.

## Features

- Account registration, login and logout using JWT and HTTP-only cookies.
- One-to-one messaging with real-time delivery through Socket.IO.
- Persistent users and messages in MongoDB.
- Online presence and user list updates.
- Profile and message image uploads through Cloudinary.
- React interface with Zustand state management.

## System design

```mermaid
flowchart LR
    UI[React / Vite] -->|REST requests| API[Express / Node.js]
    UI <-->|Socket.IO| WS[Realtime server]
    API --> DB[(MongoDB)]
    API --> MEDIA[Cloudinary]
    API --> WS
```

The REST API handles authentication, users and persistent message operations. Socket.IO connects authenticated users for live updates. The current presence mapping is maintained in-process; a multi-instance deployment would require shared socket coordination.

## Stack

| Layer | Tools |
| --- | --- |
| Frontend | React, Vite, Axios, Zustand |
| Backend | Node.js, Express.js, Socket.IO |
| Persistence | MongoDB, Mongoose |
| Auth | JWT, HTTP-only cookies |
| Media | Cloudinary |

## Local setup

Install Node.js, npm and access to a MongoDB instance. Clone the repository, then create a local `backend/.env` with your own settings:

```dotenv
PORT=5001
MONGODB_URI=mongodb://localhost:27017/chat
JWT_SECRET=replace-with-a-long-random-secret
NODE_ENV=development
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-key
CLOUDINARY_API_SECRET=your-secret
```

Start the backend:

```bash
cd backend
npm install
npm run dev
```

In a separate terminal, start the frontend:

```bash
cd frontend
npm install
npm run dev
```

Open the Vite URL printed in the terminal. The local API uses port 5001. Do not commit your environment file.

## Key API routes

| Method | Route | Purpose |
| --- | --- | --- |
| POST | /api/auth/signup | Register user |
| POST | /api/auth/login | Sign in |
| POST | /api/auth/logout | Sign out |
| GET | /api/auth/check | Check session |
| PUT | /api/auth/update-profile | Update profile |
| GET | /api/messages/users | List chat users |
| GET | /api/messages/chat/:id | Retrieve chat history |
| POST | /api/messages/send/:id | Send message |

## Improvements to explore

- Automated API and socket integration tests.
- Shared adapter for horizontally scaled socket servers.
- Delivery acknowledgements, stronger reconnect handling and pagination.

This repository is a personal project. Local configuration and runtime behavior should be validated before deployment.
