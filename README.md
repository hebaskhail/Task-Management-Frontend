# Task Management Frontend

A Vue 3 client for the [Task Management System](https://github.com/hebaskhail/Task-Management-System) API. Users sign in, then create, complete, filter, and delete their tasks.

## Features

- Login against the API with JWT, with a protected `/tasks` route
- Create tasks with title, description, due date, and priority
- Mark tasks as completed and delete them
- Filter by status and page through the list
- Form validation and confirmation dialogs with SweetAlert2

## Tech stack

Vue 3 (Composition API), Vue Router, Axios, SweetAlert2, Vite

## Getting started

### Prerequisites

- Node.js 18 or later
- The [Task Management System](https://github.com/hebaskhail/Task-Management-System) API running locally or deployed

### Installation

```bash
npm install
```

### Environment variables

Create a `.env` file in the project root:

| Variable | Description |
| --- | --- |
| `VITE_API_URL` | Base URL of the API, for example `http://localhost:3000/api` |

### Running

```bash
npm run dev       # start the dev server
npm run build     # build for production
npm run preview   # preview the production build
```

## Project structure

```
src/
├── API/          Axios services for auth, tasks, and users
├── components/   Login and Task pages, with task logic in a composable
├── router/       route definitions
├── store/        user and token state
└── utils/        date formatting helpers
```
