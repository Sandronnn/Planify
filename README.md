**Smart Notes — Personal Notes, Tasks & Calendar Manager**

Smart Notes is a simple web app for keeping personal notes, grouped to-do tasks, and scheduled dates together in one clean place. You can write and search notes, organize tasks by topic, and see what is coming up on a monthly calendar.

1. **Project name and description**

* **Project name:** Smart Notes — Personal Notes, Tasks & Calendar Manager
* **What it does:** A full-stack web app built with the MERN stack that lets you save notes, manage topic-based to-do lists, and track scheduled notes and due tasks on a calendar. Everything is saved safely in a real database, so your data stays even after refreshing or restarting the app.

2. **Features and functionality**

* **Notes:** Create, view, edit, and delete notes with a title (up to 100 characters) and content (up to 10,000 characters). Notes appear as clean pastel cards sorted newest first.
* **Safe delete:** Clicking delete on a note asks for confirmation first so you do not remove anything by mistake.
* **Search:** Search notes by title (full or partial words, uppercase or lowercase does not matter) and clear the search in one click.
* **Topic-grouped To-Do List:** Add tasks with an optional topic such as *College Work*, *Personal*, or *Project Development* (tasks without a topic go under *General*). Tasks with the same topic are grouped into their own section, with an **Add task** button inside each section.
* **Task actions & filtering:** Mark tasks as complete or incomplete, edit or move them between topics, delete them, switch between **All Tasks** and any topic, and see a clear empty message if a topic has no tasks left.
* **Monthly Calendar:** Move between months or jump to **Today**. Scheduled notes show a **blue** dot and due tasks show a **green** dot. Clicking any date shows all notes and tasks for that day, and clicking an item opens it for editing.
* **Helpful feedback:** Shows clear confirmation messages, friendly warnings for blank or invalid inputs, readable error messages if the server is offline, and works smoothly on desktop, tablet, and mobile screens.
* **Kept simple on purpose:** No logins/accounts, no AI text generation, no file uploads, no rich-text formatting, no reminders, and no sharing features.

3. **Technologies used**

* **Frontend (what you see):** React, Vite, JavaScript, plain CSS, Axios, and Lucide icons.
* **Backend (behind the scenes):** Node.js and Express.
* **Database:** MongoDB (with Mongoose), run locally using Docker.
* **Other tools:** Git, GitHub, VS Code, and the **CodeZero AI IDE extension** (`frigga.code0`).

4. **Application architecture**

* The project is split into two main folders: **client** (the website interface) and **server** (the backend that saves and sends data).
* Inside **client/src/** are the screens and building blocks: Header (Notes, Todos, Calendar tabs), SearchBar, NotesGrid, NoteCard, NoteEditor, TodoList, TodoEditor, CalendarView, confirmation dialog, loading/empty states, and message banners.
* Inside **server/** the code is organized neatly into database connection, data models (`Note`, `Todo`, `TodoFolder`, and `TodoList`), request handlers, routes, error handling, and helper checks.
* The frontend talks to the backend for all real data (no fake or hardcoded sample notes):
  * **Notes:** create, list, view one, update, delete, search by title, and filter by date range (`/api/notes`).
  * **Tasks:** create, list, update, delete, filter by topic or completion, and filter by date range (`/api/todos`).
* Dates are stored as plain calendar dates (year-month-day) so they never shift to the wrong day across time zones.

5. **Setup and installation**

You need **Git**, **Node.js** (20 or newer recommended), **npm**, and **Docker Desktop** installed on your computer.

* **Step 1 — Get the project and start the database:**
```powershell
git clone https://github.com/Gowshik-06/SmartNotes.git
cd SmartNotes
docker compose up -d
```

* **Step 2 — Set up the backend:**
```powershell
cd server
Copy-Item .env.example .env
npm install
```
  The default settings connect to the local database on port `27017` and run the backend on port `5000`.

* **Step 3 — Set up the frontend (in a second terminal):**
```powershell
cd client
Copy-Item .env.example .env
npm install
```
  The default setting points to `http://localhost:5000/api`. Never commit `.env` files to GitHub.

6. **Run the application**

* **Start the backend** (inside the `server` folder):
```powershell
npm run dev
```
  Wait until you see that MongoDB is connected and the server is running on **http://localhost:5000**.

* **Start the frontend** (inside the `client` folder, in a second terminal):
```powershell
npm run dev
```
  Open **http://localhost:5173** in your browser.

* **Other helpful commands:**
  * Run `npm start` inside `server` to start without auto-reload.
  * Run `npm run lint` inside `client` to check code quality.
  * Run `npm run build` inside `client` to create the production build.
  * Run `docker compose down` from the project root to stop the database (your saved notes and tasks stay safe).

7. **AI development experience**

* This project was built step by step using the **CodeZero AI IDE extension** (`frigga.code0`) inside VS Code, guided by simple written rule files in **Agents/** (`project.md`, `frontend.md`, `backend.md`, and `tester.md`).
* CodeZero helped speed up creating folders, setting up the database, building the screens, and adding new features while keeping the code neat and simple.
* Working in small phases helped a lot: every feature was checked and tested right after building it instead of waiting until the end. Some generated code had small mistakes, so careful review and real testing were always essential.
* Main project milestones in Git history: setup (`6abf343`), database connection (`e1e4df9`), notes backend (`d5a9625`), notes interface (`3942445`), integration fixes (`48e2031`), basic to-do list (`01a10e2`), topic-grouped tasks (`82113f5`), integrated calendar and UX fixes (`7ce1ac3`), and hierarchical folders and independent todo lists (`3e8abac`).

8. **CodeZero activities and independent verification**

* **(a) Project setup and database connection**
  * **How CodeZero helped:** Set up the separate frontend and backend folders, prepared the Docker database setup, created the note data model, and made sure the server connects to the database before starting.
  * **What I checked independently:** Tested that the server refuses to start when the database is turned off, checked that blank or overly long notes are rejected, saved and deleted real test notes in MongoDB, and removed an extra tool that caused security warnings.
  * **Final outcome:** The project starts cleanly, connects reliably, and keeps saved data safe.

* **(b) Notes backend and error handling**
  * **How CodeZero helped:** Built the create, view, edit, delete, and search actions for notes along with clear error messages for bad inputs or missing notes.
  * **What I checked independently:** Tested every action against the live server with valid, blank, overly long, and invalid inputs, plus special characters in search. Found and fixed a browser access rule issue and an outdated database option warning.
  * **Final outcome:** All note actions return clean, consistent responses without exposing internal error details.

* **(c) Frontend design and live integration**
  * **How CodeZero helped:** Created the warm, clean interface, reusable components (header, search bar, note cards, editor, delete confirmation, loading and empty screens), and connected every button to the real backend.
  * **What I checked independently:** Clicked through every flow in a real browser, checked mobile and desktop layouts for unwanted side-to-side scrolling, improved text contrast for easier reading, and tested what happens when the backend goes offline and comes back. Found and fixed three sync issues (ghost cards after deleting/editing a removed note, and showing a new note created during a search).
  * **Final outcome:** All five core note features work smoothly on phone and desktop screens with clear error recovery.

* **(d) Topic-grouped To-Do List**
  * **How CodeZero helped:** Added the task model, backend actions, and simple task screens so users can add a topic name, group tasks into separate lists, filter by topic, mark tasks done, and edit or delete them.
  * **What I checked independently:** Reviewed the suggested starter code and fixed several issues (wrong icon names, broken form validation, missing data checks, and layout styles). Tested creating, grouping, filtering, moving tasks between topics, checking off, deleting, and empty-topic messages in a real browser, while confirming Notes still worked.
  * **Final outcome:** Users can manage independent task lists such as *College Work*, *Personal*, and *Project Development* alongside their notes.

* **(e) Monthly Calendar integration**
  * **How CodeZero helped:** Added optional dates to existing notes and tasks, date pickers in both editors, colored date badges, the monthly calendar screen, and the **Notes | Todos | Calendar** top navigation tabs.
  * **What I checked independently:** Verified that invalid dates (like February 30) are rejected, blue (notes) and green (tasks) dots appear on the right days, moving dates between months updates the calendar immediately, deleting items removes their dots, no extra database collections were added, and code checks and build passed with no errors.
  * **Final outcome:** Notes and tasks show up on the correct calendar dates without shifting days across time zones, and existing features keep working properly.

* **Honest remaining notes:**
  * Automated test scripts were run during verification but are not permanently saved inside the project yet.
  * Browser checks were done in Chrome (desktop and mobile screen sizes), not on physical phones or other browsers like Firefox/Safari.
