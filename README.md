# Todo App

A full-stack Todo application deployed with Vercel (frontend), Render (backend) and Neon (database).

🔗 Live Demo: https://todo-list-nu-seven-44.vercel.app

## Tech Stack

| Layer          | Technology                  |
| -------------- | --------------------------- |
| Frontend       | React, TypeScript           |
| Backend        | NestJS, TypeScript          |
| Database       | PostgreSQL (via Prisma ORM) |
| Infrastructure | Vercel, Render, Neon        |

## Architecture

```
Browser → Vercel (React frontend) → Render (NestJS API) → Neon (PostgreSQL)
```

| Service | Role                                                        |
| ------- | ----------------------------------------------------------- |
| Vercel  | Hosts the React static build                                |
| Render  | Runs the NestJS API (Docker, `todo-api/`)                   |
| Neon    | Serverless PostgreSQL, accessed by the API through Prisma   |

> Previously the app ran on a single AWS EC2 instance (t2.micro) with Docker and nginx. It was migrated to managed services to remove server maintenance.

### Environment Variables

| Service  | Variable            | Description                                      |
| -------- | ------------------- | ------------------------------------------------ |
| Vercel   | `REACT_APP_API_URL` | Public URL of the Render API                     |
| Render   | `DATABASE_URL`      | Neon connection string                           |
| Render   | `CORS_ORIGIN`       | Allowed origin(s), e.g. the Vercel URL           |
| Render   | `JWT_SECRET`        | Secret used to sign JWT tokens                   |

## Features

- Add and delete tasks
- REST API with full CRUD support
- Persistent data storage with PostgreSQL

## Local Development

```bash
git clone https://github.com/Shishimai1996/todoList.git

# Backend
cd todo-api
docker compose up -d

# Frontend
cd ..
npm install
npm start
```

## Deployment

1. **Neon**: create a project and copy the connection string.
2. **Render**: create a Web Service from `todo-api/`, set `DATABASE_URL`, `CORS_ORIGIN` and `JWT_SECRET`, and run `npx prisma migrate deploy` on deploy.
3. **Vercel**: import the repository and set `REACT_APP_API_URL` to the Render service URL.
