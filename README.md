# Task Manager

A full-stack Task Management Application designed to help users organize, manage, and track their daily tasks through a clean and user-friendly interface.

## Overview

Task Manager is a web application that allows users to create an account, securely log in, and manage their personal tasks.

The project combines a responsive frontend with a RESTful backend API and a PostgreSQL database to provide a structured task management experience.

## Features

- **User Authentication:** Register and log in securely using JWT authentication.
- **Task Management:** Create, view, update, and delete tasks (CRUD operations).
- **Database Integration:** Store and manage application data using PostgreSQL.
- **Security:** JWT-based authentication and rate limiting to help protect API endpoints.
- **Responsive Interface:** Simple and user-friendly frontend.
- **REST API:** Organized backend endpoints for authentication and task operations.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Frontend structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| Express.js | REST API and server |
| PostgreSQL | Database |
| JWT | Authentication |
| npm | Package management |

## Project Structure

```text
Task-Manager/
│
├── middleware/
│   ├── auth.js
│   └── rateLimiter.js
│
├── routes/
│   ├── auth.js
│   └── tasks.js
│
├── frontend/
│   ├── index.html
│   ├── app.js
│   └── style.css
│
├── app.js
├── server.js
├── db.js
├── schema.sql
├── .env.example
├── .gitignore
└── package.json
```

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Make sure you have installed:

- [Node.js](https://nodejs.org/)
- npm
- [PostgreSQL](https://www.postgresql.org/)

### Installation

**1. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd Task-Manager
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure environment variables**

Create a `.env` file based on `.env.example` and provide your own database credentials and application configuration.

**5. Set up the database**

Create a PostgreSQL database and execute the SQL commands in `schema.sql` to initialize the required tables.

**6. Start the development server**

```bash
npm run dev
```

**7. Open the application**

Visit:

```text
http://localhost:3000
```

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Create a new account |
| POST | `/api/auth/login` | Authenticate a user |

### Tasks

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | Retrieve tasks |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |

## Security Considerations

- Passwords should be stored securely using password hashing.
- JWT authentication protects authorized routes.
- Rate limiting helps reduce brute-force login attempts.
- Environment variables are used to keep sensitive configuration out of source code.

## Future Improvements

- Task deadlines and priority levels.
- Task filtering and search.
- Task status tracking.
- Dashboard with task statistics.
- Improved UI and user experience.

## Author

Developed as a full-stack development project to practice
