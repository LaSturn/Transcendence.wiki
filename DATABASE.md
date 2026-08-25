# Database Schema

This document describes the database structure owned by the **P4 block (Auth / User Management)**.
Database: **PostgreSQL**, accessed through **Prisma**. Columns are `snake_case` in the
database and mapped to `camelCase` on the frontend by Prisma.

> A visual diagram of the schema is available in the same folder: `docs/assets/db_schema.png`.

## Overview

Two tables belong to this block:

- `users` — one row per registered account.
- `friendships` — the relationship between two users (friend request, acceptance, block).

The friends system is modelled with a single **self-referential** table: both foreign keys
in `friendships` point back to `users.id`. A friend is not a separate entity, it is a `user`
seen through a `friendship`.

## Table: `users`

| Column           | Type      | Constraints                    | Notes                                        |
|------------------|-----------|--------------------------------|----------------------------------------------|
| `id`             | SERIAL    | PRIMARY KEY                    | Auto-incremented identifier.                 |
| `username`       | VARCHAR   | UNIQUE, NOT NULL               | Public display name.                         |
| `email`          | VARCHAR   | UNIQUE, NOT NULL               | Never exposed to the frontend.               |
| `password_hash`  | VARCHAR   | NOT NULL                       | bcrypt hash. Never exposed to the frontend.  |
| `avatar_url`     | VARCHAR   | NOT NULL                       | Path to the avatar file. A default is used if none is uploaded. |
| `created_at`     | TIMESTAMP | NOT NULL, default `now()`      | Account creation time.                       |
| `updated_at`     | TIMESTAMP | NOT NULL                       | Last profile update.                         |

### Reserved columns (bonus, nullable)

These columns are created now but left `NULL` if the related bonus module is not implemented.
The point is to avoid altering the table later: structural decisions are made early, additive
features are deferred.

| Column           | Type      | Notes                                        |
|------------------|-----------|----------------------------------------------|
| `oauth_provider` | VARCHAR   | NULL. For the OAuth 2.0 module (e.g. `42`).   |
| `oauth_id`       | VARCHAR   | NULL. Provider-side user id.                  |
| `twofa_secret`   | VARCHAR   | NULL. For the 2FA module.                     |
| `twofa_enabled`  | BOOLEAN   | NULL / default `false`. Whether 2FA is on.    |

## Table: `friendships`

| Column         | Type      | Constraints                         | Notes                                           |
|----------------|-----------|-------------------------------------|-------------------------------------------------|
| `id`           | SERIAL    | PRIMARY KEY                         | Auto-incremented identifier.                    |
| `requester_id` | INTEGER   | FOREIGN KEY -> `users.id`, NOT NULL | The user who sent the request.                  |
| `addressee_id` | INTEGER   | FOREIGN KEY -> `users.id`, NOT NULL | The user who received the request.              |
| `status`       | VARCHAR   | NOT NULL                            | One of `pending`, `accepted`, `blocked`.        |
| `created_at`   | TIMESTAMP | NOT NULL, default `now()`           | When the relationship row was created.          |

### Reserved column (optional, block feature)

| Column         | Type      | Notes                                           |
|----------------|-----------|-------------------------------------------------|
| `blocked_by`   | INTEGER   | FOREIGN KEY -> `users.id`, NULL. Set only when `status = 'blocked'`, to record who initiated the block. |

## Design notes

- **Friendship is mutual, blocking is directional.** Because a friendship between users 42 and
  77 can be stored as `(42, 77)` or `(77, 42)`, queries must check both directions
  (`WHERE (requester_id, addressee_id) IN ((42,77),(77,42))`). Blocking, on the other hand, has
  a direction, which is why `blocked_by` exists.
- **No sensitive data leaves the backend.** `password_hash` and `email` are never included in
  the `User` object returned to the frontend.

## Online status is NOT stored here

`is_online` is deliberately **not** a column. Online status is a temporary value: it lives in
**Redis** (a `Set`, e.g. `online_users`), written by the **Go real-time service (P3)** on socket
connect / disconnect. The NestJS backend reads it **on demand** with `SISMEMBER online_users <id>`
when it serves a profile or a friends list, in order to fill the `isOnline` field exposed to the
frontend.

![db_schema](./assets/db_schema.png)

## User object exposed to the frontend

```ts
type User = {
  id: number;
  username: string;
  avatarUrl: string;
  isOnline: boolean; // read from Redis at request time, not stored in the users table
};
```
