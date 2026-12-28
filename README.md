<div align="center">

# Planify

### Notes, tasks, and dates — organized in one workspace.

Planify is a full-stack personal organizer for capturing notes, structuring to-dos, and keeping track of important dates. Create your own folders and lists, find notes quickly, and see scheduled items on a monthly calendar.

![React](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646cff?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?logo=mongodb&logoColor=white)

</div>

## ✨ What you can do

- **Keep useful notes:** Create, edit, search, schedule, and remove notes.
- **Shape your task space:** Organize tasks into folders and independent lists, then rename or remove them as needed.
- **Track progress:** Update task details, mark tasks complete, and filter by completion, location, or due date.
- **See the month at a glance:** Browse dates and view notes and tasks scheduled for a selected day.
- **Stay oriented:** Get clear empty, loading, confirmation, and error states across desktop and mobile layouts.

## 🧰 Built with

| Area | Tools |
| --- | --- |
| User interface | React, Vite, JavaScript, CSS |
| Icons and requests | Lucide React, Axios |
| API | Node.js, Express |
| Data storage | MongoDB, Mongoose |
| Local database | Docker Compose |

## 🚀 Run Planify locally

### Requirements

- Git
- Node.js and npm
- Docker Desktop (or Docker Engine with Compose)

### 1. Get the code and start MongoDB

```powershell
git clone https://github.com/Sandronnn/Planify.git
cd Planify
docker compose up -d
```

### 2. Configure the environment

From the project root, copy the example environment files:

```powershell
Copy-Item server/.env.example server/.env
Copy-Item client/.env.example client/.env
```

The provided defaults use MongoDB at `127.0.0.1:27017`, the API at `http://localhost:5000`, and the frontend at `http://localhost:5173`. Keep local `.env` files private; do not commit secrets or local configuration.

### 3. Install dependencies and start the API

In a terminal:

```powershell
cd server
npm install
npm run dev
```

The API starts at `http://localhost:5000` after connecting to MongoDB.

### 4. Start the web app

Open a second terminal from the project root:

```powershell
cd client
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

## 🗂️ Project map

```text
Planify/
├── client/       React + Vite application
│   └── src/
│       ├── api/          API clients for notes and tasks
│       ├── components/   Editors, calendar, lists, and shared UI
│       └── utils/        Date and task-tree helpers
├── server/       Express API and MongoDB models
│   ├── config/           Database connection
│   ├── controllers/     Request handling
│   ├── models/           Notes, tasks, folders, and lists
│   └── routes/           REST endpoints
└── docker-compose.yml   Local MongoDB service
```

## 🔌 API at a glance

All endpoints are served from `http://localhost:5000/api` by default.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET`, `POST` | `/notes` | List/search notes or create one |
| `GET`, `PUT`, `DELETE` | `/notes/:id` | Read, update, or remove a note |
| `GET`, `POST` | `/todos` | Filter tasks or create one |
| `GET` | `/todos/tree` | Retrieve folders, lists, and task counts |
| `POST`, `PUT`, `DELETE` | `/todos/folders` | Create, rename, or remove a folder |
| `POST`, `PUT`, `DELETE` | `/todos/lists` | Create, rename, or remove a task list |
| `PUT`, `DELETE` | `/todos/:id` | Update or remove a task |

## ⚙️ Configuration and data

- Server settings are read from `server/.env`: `PORT`, `MONGO_URI`, and `CLIENT_URL`.
- The frontend API base URL can be set with `VITE_API_URL` in `client/.env`.
- MongoDB runs in Docker with a named volume, so stopping the container does not remove saved data.
- To stop the local database, run `docker compose down` from the project root. Avoid `docker compose down -v` unless you intend to delete the database volume and its data.

## 🛠️ Useful development commands

Run each command from its corresponding folder:

| Folder | Command | Result |
| --- | --- | --- |
| `server/` | `npm run dev` | Start the API with Node watch mode |
| `server/` | `npm start` | Start the API normally |
| `client/` | `npm run dev` | Start the Vite development server |
| `client/` | `npm run lint` | Check frontend code with Oxlint |
| `client/` | `npm run build` | Create a production frontend build |
| `client/` | `npm run preview` | Preview the production build locally |

---

<div align="center">

**Plan your notes. Organize your tasks. Keep your days in view.**

</div>
