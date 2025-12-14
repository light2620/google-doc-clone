## ⭐ Introduction
 This project is a clone of 'Google Docs', designed to provide a collaborative document editing experience similar to Google Docs. It allows multiple users to create, edit, and collaborate on documents in real-time.

## 🟢 Features

- **Document Creation and Storage:** Users can create new documents and store them securely in the database.
- **Real-time Document Editing:** Multiple users can collaborate and edit the same document simultaneously, with changes reflected instantly for all participants.
- **Real-time Sync:** Changes made by different users are automatically synchronized across all connected clients, ensuring seamless collaboration.
- **Rich Text Editing:** The Quill text editor provides a rich editing experience, allowing users to format text, add images, and more.

## 🔧 Tech-Stack 

- **Frontend:**
  - React.js
  - Quill
  - shadcn/ui

- **Backend:**
  - Node.js
  - Socket.io

- **Database:**
  - MongoDB

- **Other Tools:**
  - TypeScript
 

## ▶️ Getting Started

To get a local copy up and running, please follow these simple steps.

### 🟡 Prerequisites

Here's what you need to be able to run the application locally:

- Node.js (Version: >=18.x)
- MongoDB
- npm / yarn

## 💻 Development

### 🟢 Setup

1. Clone the repo. (or fork https://github.com/KshitijTodkar48/Google-Docs-Clone/fork).

   ```sh
   git clone https://github.com/KshitijTodkar48/Google-Docs-Clone.git
   ```

2. Go to the server directory.
 
   ```sh
   cd server
   ```

3. Install packages with npm/yarn.

   ```sh
   npm install
   ```
   or
   
   ```sh
   yarn install
   ```

   
# Google-Docs-Clone

Collaborative rich-text editor inspired by Google Docs — real-time editing, live sync across clients, and a lightweight server backend.

**Repository structure (high level)**

- `client/` — Vite + React + TypeScript front-end (Quill-based editor, UI components).
- `server/` — Node.js backend (document persistence, WebSocket/Socket.io integration).
- `docker-compose.yml` — optional Docker setup to run client + server together.

## Key Features

- Real-time collaborative editing with live sync between multiple users
- Rich-text editing powered by Quill
- Server-backed document storage (MongoDB)
- Simple REST and WebSocket endpoints for document CRUD and real-time events
- Docker-ready for quick local full-stack runs

## Tech Stack

- Frontend: React, Vite, TypeScript, Quill, Tailwind CSS
- Backend: Node.js, Express (or minimal HTTP server), Socket.io (real-time)
- Database: MongoDB (connection via `DATABASE_URL` env)
- Dev / Ops: Docker, Docker Compose

## Quickstart (Local)

Prerequisites: Node.js 18+, npm or yarn, MongoDB (local or cloud).

1. Clone the repository

```bash
git clone
cd Google-Docs-Clone
```

2. Start the backend

```bash
cd server
npm install
# create a .env with DATABASE_URL and CLIENT_ORIGIN
npm run dev
```

Default: backend runs at `http://localhost:3000`.

3. Start the frontend

```bash
cd ../client
npm install
# create a .env with VITE_SERVER_URL=http://localhost:3000
npm run dev
```

Default: frontend runs at `http://localhost:5173`.


## Environment Variables

- `server/.env`:
  - `DATABASE_URL` — MongoDB connection string (required)
  - `CLIENT_ORIGIN` — frontend origin (e.g. `http://localhost:5173`)

- `client/.env`:
  - `VITE_SERVER_URL` — backend URL (e.g. `http://localhost:3000`)

## Useful NPM Scripts

- `server`: `npm run dev` — run backend in development
- `client`: `npm run dev` — run frontend in development
- `docker-compose up` — run full stack via Docker





