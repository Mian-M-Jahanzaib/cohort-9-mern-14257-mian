# NoteVault

A full-stack notes app with private accounts, a rich text editor, and a REST API backed by MySQL.

I built it on my own during the **10Pearls 10PShine internship program (Cohort 9)**, July to September 2026. The work went through 7 pull requests, each reviewed by CodeRabbit and merged by my mentor.

![Dashboard with four notes, search and sorting](screenshots/dashboard.png)

## Features

- Sign up, log in and log out, with each user seeing only their own notes
- Create, edit, view and delete notes in a rich text editor (bold, italic, strikethrough, lists)
- Search notes with highlighted matches, and sort by newest or oldest
- Hide note contents on the dashboard
- Edit your profile name and upload an avatar

## Tech stack

| Part | Tools |
| --- | --- |
| Frontend | React 19, React Router, Vite, Tailwind CSS, Tiptap |
| Backend | Node.js, Express 5 |
| Database | MySQL |
| Testing | Mocha, Chai, Supertest |
| Logging and quality | Pino, SonarQube, CodeRabbit, ESLint |

## Screenshots

| Home | Editor |
| --- | --- |
| ![Home page](screenshots/home.png) | ![Note editor](screenshots/editor.png) |

## Security

- Passwords are hashed with bcrypt.
- The login token is a JWT kept in an HttpOnly, SameSite cookie, so page scripts can't read it.
- Every note query checks the owner's user ID, so one user can't read or change another user's notes.
- SQL queries use parameters, and note HTML is sanitized with DOMPurify before it is saved.
- Login and sign-up are limited to 20 attempts per 15 minutes per IP address, and the whole API to 100 requests.
- Avatars must be JPG, PNG or WebP, up to 2 MB.

## API

All routes marked "Yes" need the login cookie.

| Method | Route | Login needed | What it does |
| --- | --- | --- | --- |
| POST | `/api/auth/signup` | No | Create an account |
| POST | `/api/auth/login` | No | Log in |
| POST | `/api/auth/logout` | No | Log out |
| GET | `/api/auth/me` | Yes | Get the profile and note count |
| PUT | `/api/auth/profile` | Yes | Update name and avatar |
| GET | `/api/notes` | Yes | List your notes |
| POST | `/api/notes` | Yes | Create a note |
| PUT | `/api/notes/:id` | Yes | Update a note |
| DELETE | `/api/notes/:id` | Yes | Delete a note |

## Run it locally

You need Node.js 22.22.2 or newer in the 22 line (or 24.15+) and MySQL.

**1. Create the database.** The tables are created automatically on first start.

```sql
CREATE DATABASE notes_app;
```

**2. Start the backend**

```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

Before running it, fill in your MySQL password and a random `JWT_SECRET` in `.env`. The API runs on `http://localhost:5000`.

**3. Start the frontend** in a second terminal

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## Tests

The backend has 9 API tests covering sign-up, login, note create/read/update/delete and blocked access without a login. They cover 76% of the backend code.

The tests empty the database they run on, so they refuse to start unless its name contains `test`. Create one first:

```sql
CREATE DATABASE notes_app_test;
```

Then set `DB_NAME=notes_app_test` in `backend/.env` and run:

```bash
cd backend
npm test
```

## Project structure

```
backend/src
  config/        MySQL connection and table setup
  controllers/   Auth and notes logic
  middlewares/   Login check and error handler
  routes/        API routes, rate limits, avatar upload
  tests/         API tests
frontend/src
  pages/         Home, Login, Signup, Dashboard
  components/    Layout, note editor, note viewer, profile
```

## Author

**Mian Muhammad Jahanzaib**, Full-Stack Developer

[Portfolio](https://mian-m-jahanzaib.github.io) · [LinkedIn](https://linkedin.com/in/mian-m-jahanzaib) · [GitHub](https://github.com/Mian-M-Jahanzaib)
