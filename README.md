# Task Manager API

A production-style REST API built with **NestJS**, **TypeORM**, and **PostgreSQL** featuring JWT authentication, modular architecture, and full CRUD operations for Users, Tasks, and Categories.

## Features

- JWT-based authentication (register / login)
- Users, Tasks, and Categories with relations
- Task filtering by status, priority, category, and text search
- Input validation via class-validator
- Password hashing with bcrypt
- Modular, clean NestJS architecture

## Prerequisites

- Node.js >= 18
- PostgreSQL running locally (or remote)

## Setup

1. **Install dependencies**

```bash
npm install
```

2. **Configure environment**

Copy `.env.example` to `.env` and update the values:

```bash
cp .env.example .env
```

3. **Create the database**

```sql
CREATE DATABASE task_manager;
```

> TypeORM `synchronize: true` will auto-create tables on first run. Disable this in production and use migrations instead.

4. **Run the application**

```bash
# development
npm run start:dev

# production
npm run build
npm run start:prod
```

The API will be available at `http://localhost:3000/api`.

## API Endpoints

### Auth (public)

| Method | Endpoint             | Description         |
|--------|----------------------|---------------------|
| POST   | `/api/auth/register` | Register a new user |
| POST   | `/api/auth/login`    | Login, get JWT      |

### Users (protected -- Bearer token required)

| Method | Endpoint             | Description          |
|--------|----------------------|----------------------|
| GET    | `/api/users/profile` | Get current profile  |
| PATCH  | `/api/users/profile` | Update current profile |

### Categories (protected)

| Method | Endpoint               | Description         |
|--------|------------------------|---------------------|
| POST   | `/api/categories`      | Create a category   |
| GET    | `/api/categories`      | List all categories |
| GET    | `/api/categories/:id`  | Get single category |
| PATCH  | `/api/categories/:id`  | Update category     |
| DELETE | `/api/categories/:id`  | Delete category     |

### Tasks (protected, scoped to authenticated user)

| Method | Endpoint          | Description                  |
|--------|-------------------|------------------------------|
| POST   | `/api/tasks`      | Create a task                |
| GET    | `/api/tasks`      | List tasks (with filters)    |
| GET    | `/api/tasks/:id`  | Get single task              |
| PATCH  | `/api/tasks/:id`  | Update a task                |
| DELETE | `/api/tasks/:id`  | Delete a task                |

**Task filters** (query params on `GET /api/tasks`):

- `status` -- `OPEN`, `IN_PROGRESS`, `DONE`
- `priority` -- `LOW`, `MEDIUM`, `HIGH`
- `categoryId` -- UUID of a category
- `search` -- text search on title and description

## Example Requests

### Register

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name": "John", "email": "john@example.com", "password": "secret123"}'
```

### Login

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "john@example.com", "password": "secret123"}'
```

### Create a Task (with token)

```bash
curl -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <YOUR_TOKEN>" \
  -d '{"title": "Finish project", "priority": "HIGH"}'
```

### Filter Tasks

```bash
curl "http://localhost:3000/api/tasks?status=OPEN&priority=HIGH" \
  -H "Authorization: Bearer <YOUR_TOKEN>"
```

## Project Structure

```
src/
  app.module.ts              # Root module
  main.ts                    # Bootstrap with validation, CORS, prefix
  config/
    database.config.ts       # TypeORM database configuration
  common/
    decorators/              # Custom decorators (@GetUser)
    enums/                   # TaskStatus, TaskPriority enums
  auth/                      # Auth module (register, login, JWT)
  users/                     # Users module (profile)
  categories/                # Categories module (full CRUD)
  tasks/                     # Tasks module (full CRUD + filtering)
```
