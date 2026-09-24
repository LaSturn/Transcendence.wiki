# Local Development Launcher

## Overview

The root `Makefile` provides a simple way to start and test the local Transcendence development environment.

Instead of manually starting Docker infrastructure, the Chat service, and the React frontend in separate terminals, the development environment can be started with:

```bash
make dev
```

This is especially useful for testing features that depend on several services at the same time, such as:

- authentication;
- protected frontend routes;
- JWT cookies;
- private Chat;
- Socket.IO authentication;
- frontend/backend integration.

---

## Purpose

The Transcendence application is composed of several independent services.

The Docker infrastructure currently starts:

```text
PostgreSQL
Redis
Backend
Game service
NGINX
```

The following development services run locally outside Docker:

```text
Chat service
Frontend Vite server
```

Without the Makefile, testing the complete application requires starting these parts separately.

The Makefile provides a common development interface:

```text
make dev
    │
    ├── Docker infrastructure
    │
    ├── Chat service
    │
    └── Frontend
```

This makes local testing faster and more reproducible.

---

# Requirements

Before using the Makefile, make sure the following tools are installed:

- Docker
- Docker Compose
- Node.js
- npm
- GNU Make

The project dependencies should also be installed.

They can be installed with:

```bash
make install
```

The Docker environment configuration must exist at:

```text
infra/.env
```

Important:

```text
infra/.env
```

contains local environment values such as `JWT_SECRET` and must not be committed if it contains secrets.

---

# Main development workflow

## Start the complete environment

From the repository root:

```bash
make dev
```

This starts:

```text
PostgreSQL
Redis
Backend
Game service
NGINX
Chat service
Frontend
```

Once startup is complete, the frontend is available at:

```text
http://localhost:5173
```

The Chat service listens on:

```text
http://localhost:3100
```

NGINX is exposed locally on:

```text
https://localhost:8443
```

---

## Authentication

The development launcher does **not** generate or inject a JWT into the frontend.

Authentication uses the real application flow.

The user logs in normally through the frontend:

```text
Browser
   │
   │ POST /api/auth/login
   ▼
NGINX
   │
   ▼
Backend
   │
   │ creates signed JWT
   ▼
Browser receives httpOnly jwt cookie
```

The browser stores the JWT cookie.

Because the cookie is `httpOnly`, the frontend JavaScript does not read the token directly.

Authenticated frontend requests use:

```ts
credentials: "include"
```

and the browser automatically sends the cookie.

---

# Chat authentication

The Backend and Chat service must validate JWTs using the same secret.

The value is stored in:

```text
infra/.env
```

For example:

```text
JWT_SECRET=...
```

Docker Compose provides this value to the Backend.

The Makefile also loads the same environment before starting the Chat service.

Conceptually:

```text
                 infra/.env
                     │
                     │ JWT_SECRET
              ┌──────┴──────┐
              │             │
              ▼             ▼
           Backend      Chat service
```

This allows the Chat service to verify the JWT created by the Backend.

---

## Socket.IO authentication flow

After login, the frontend connects to the Chat service with:

```ts
withCredentials: true
```

The browser therefore sends the JWT cookie during the Socket.IO connection.

The Chat service reads the cookie from:

```ts
socket.handshake.headers.cookie
```

It then:

```text
extracts jwt cookie
        ↓
verifies JWT
        ↓
reads payload.sub
        ↓
gets authenticated userId
```

The sender ID is therefore derived from the authenticated JWT.

The frontend does **not** send an authoritative `senderId`.

---

# Testing private Chat

A convenient way to test private messaging is to use two independent browser sessions.

For example:

```text
Normal browser window
→ Login as User A

Private / Incognito window
→ Login as User B
```

Open:

```text
http://localhost:5173/chat
```

in both windows.

The Chat service logs authenticated connections such as:

```text
User 4 connected with socket ...
User 3 connected with socket ...
```

The first number is the authenticated application user ID.

The Socket.IO ID is separate and should not be used as the application user ID.

For example:

```text
Alice
userId = 4

Elodie
userId = 3
```

Alice can send a private message using:

```text
Recipient ID: 3
```

and Elodie can answer using:

```text
Recipient ID: 4
```

This tests the complete flow:

```text
Frontend
   ↓
JWT cookie
   ↓
Socket.IO connection
   ↓
Chat JWT verification
   ↓
authenticated senderId
   ↓
private message routing
   ↓
recipient frontend
```

---

# Available Make commands

## `make dev`

Start the complete local development environment.

```bash
make dev
```

It:

1. builds and starts the Docker infrastructure;
2. loads variables from `infra/.env`;
3. starts the Chat service;
4. starts the frontend Vite server;
5. keeps both local development processes attached to the terminal.

The frontend is forced to use port `5173`.

This is intentional because the Chat service currently allows:

```text
http://localhost:5173
```

as its development CORS origin.

If port `5173` is already occupied, Vite stops instead of silently switching to another port.

---

## `make infra-up`

Start only the Docker infrastructure.

```bash
make infra-up
```

This starts:

```text
PostgreSQL
Redis
Backend
Game service
NGINX
```

Equivalent infrastructure is defined in:

```text
infra/docker-compose.yml
```

---

## `make infra-down`

Stop and remove the Docker infrastructure containers.

```bash
make infra-down
```

Use this after development when the Docker services are no longer needed.

---

## `make frontend`

Start only the frontend development server.

```bash
make frontend
```

The frontend runs on:

```text
http://localhost:5173
```

This is useful when the infrastructure is already running and only frontend work is being performed.

---

## `make chat`

Start only the Chat service.

```bash
make chat
```

The Makefile first loads:

```text
infra/.env
```

so that the Chat service receives the same:

```text
JWT_SECRET
```

as the Backend.

The Chat service listens on port:

```text
3100
```

---

## `make logs`

Follow Docker infrastructure logs.

```bash
make logs
```

This is useful for debugging:

- Backend requests;
- Docker startup problems;
- NGINX;
- database startup;
- Game service behavior.

Stop following the logs with:

```text
Ctrl+C
```

---

## `make check`

Run the main frontend and Chat checks.

```bash
make check
```

Currently this runs:

```bash
npm --prefix frontend run lint
npm --prefix frontend run build
npm --prefix chat-service run build
```

It verifies:

```text
Frontend ESLint
Frontend TypeScript + Vite build
Chat service TypeScript build
```

This command should be run before opening or updating a Pull Request involving these modules.

---

## `make install`

Install frontend and Chat service dependencies using their lock files.

```bash
make install
```

It runs:

```bash
npm --prefix frontend ci
npm --prefix chat-service ci
```

---

# Stopping the development environment

When `make dev` is running, press:

```text
Ctrl+C
```

The Makefile stops the locally launched:

```text
Frontend
Chat service
```

Docker containers intentionally remain running.

To stop the Docker infrastructure:

```bash
make infra-down
```

A complete development session therefore typically looks like:

```bash
make dev

# Test the application...

# Ctrl+C

make infra-down
```

---

# Internal implementation

The Makefile defines the Docker Compose command once:

```makefile
COMPOSE := docker compose \
	--env-file infra/.env \
	-f infra/docker-compose.yml
```

This ensures all Docker commands use the same:

```text
Compose file
Environment file
```

---

## Starting the Chat service

The Chat service requires:

```text
JWT_SECRET
```

The Makefile exports variables from `infra/.env` before starting it:

```makefile
set -a
source infra/.env
set +a
npm --prefix chat-service run dev
```

`set -a` causes loaded shell variables to be exported automatically to child processes.

As a result:

```text
infra/.env
   ↓
JWT_SECRET
   ↓
chat-service
```

---

## Starting frontend and Chat together

Inside `make dev`, the two local services are started in the background.

Conceptually:

```text
Chat service &
Frontend &
```

Their process IDs are stored:

```text
CHAT_PID
FRONTEND_PID
```

A shell `trap` is registered so that when `make dev` is interrupted, these processes are stopped.

Conceptually:

```text
Ctrl+C
   ↓
trap
   ↓
kill Chat process
kill Frontend process
```

This avoids leaving the local Vite or Chat development processes running after the command has been stopped.

---

# Current development architecture

The local environment currently looks like:

```text
Browser
   │
   │ http://localhost:5173
   ▼
React / Vite
   │
   ├──────── HTTP /api/* ────────┐
   │                             │
   │                             ▼
   │                      NGINX :8443
   │                             │
   │                             ▼
   │                      Backend NestJS
   │                        │         │
   │                        │         │
   │                        ▼         ▼
   │                  PostgreSQL    Redis
   │
   │
   └──── Socket.IO + JWT cookie ───► Chat service :3100
```

The Chat service currently runs directly on the host during development rather than inside Docker.

---

# Why this launcher is useful

The launcher does not change application behavior.

Its purpose is to make the existing development environment easier to reproduce.

Instead of manually coordinating multiple terminals and environment variables, developers can use:

```bash
make dev
```

and test the complete application stack.

This is particularly useful for integration tests involving:

```text
authentication
JWT cookies
frontend protected routes
Socket.IO authentication
private Chat
multi-user browser testing
```

The important principle is that the launcher keeps the **real authentication flow** intact rather than bypassing it with development-only tokens.