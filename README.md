<div align="center">

# Contact Management RESTful API

A clean, type-safe RESTful API for managing users, contacts, and addresses — built with **TypeScript**, **Express**, **Prisma**, **PostgreSQL**, and **Zod**.

[![TypeScript](https://img.shields.io/badge/TypeScript-5.4-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Express](https://img.shields.io/badge/Express-4.18-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Prisma](https://img.shields.io/badge/Prisma-5.10-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Zod](https://img.shields.io/badge/Zod-3.22-3E67B1?style=for-the-badge&logo=zod&logoColor=white)](https://zod.dev/)
[![Jest](https://img.shields.io/badge/Jest-29.7-C21325?style=for-the-badge&logo=jest&logoColor=white)](https://jestjs.io/)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue?style=for-the-badge)](https://opensource.org/licenses/ISC)

</div>

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Database Schema](#database-schema)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)
- [Available Scripts](#available-scripts)
- [Testing](#testing)
- [License](#license)

---

## Features

- **User Authentication & Profile Management** — Registration, login with `bcrypt` password hashing, UUID token-based authentication via `X-API-TOKEN`, profile retrieval/updates, and logout.
- **Contact Management** — Full CRUD operations for contacts with paginated search filtering by `name`, `email`, and `phone`.
- **Address Management** — Manage multiple addresses linked to each contact (create, read, update, delete, list).
- **Schema Validation** — Strict request payload validation powered by **Zod**.
- **Centralized Error Handling & Logging** — Custom `ResponseError` middleware and structured logging via **Winston**.
- **Integration Test Suite** — End-to-end API tests written with **Jest** and **Supertest**.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | TypeScript (`5.4`) |
| **Runtime & Framework** | Node.js, Express (`4.18`) |
| **ORM & Database** | Prisma (`5.10`), PostgreSQL |
| **Validation** | Zod (`3.22`) |
| **Security** | Bcrypt (`5.1`), UUID (`9.0`) |
| **Logging** | Winston (`3.12`) |
| **Testing & Linting** | Jest (`29.7`), Supertest (`6.3`), `ts-standard` |

---

## Database Schema

```mermaid
erDiagram
    users ||--o{ contacts : "has many"
    contacts ||--o{ addresses : "has many"

    users {
        varchar(100) username PK
        varchar(100) password
        varchar(100) name
        varchar(100) token "nullable"
    }

    contacts {
        int id PK "autoincrement"
        varchar(100) first_name
        varchar(100) last_name "nullable"
        varchar(100) email "nullable"
        varchar(20) phone "nullable"
        varchar(100) username FK
    }

    addresses {
        int id PK "autoincrement"
        varchar(255) street "nullable"
        varchar(100) city "nullable"
        varchar(100) province "nullable"
        varchar(100) country
        varchar(10) postal_code
        int contact_id FK
    }
```

---

## Project Structure

```text
management-api/
├── doc/                        # Detailed API specification docs
│   ├── user.md
│   ├── contact.md
│   └── address.md
├── prisma/
│   ├── migrations/             # Prisma database migrations
│   └── schema.prisma           # Database models & relations
├── src/
│   ├── application/            # Express app, Prisma client, Winston logger
│   ├── controller/             # Request handlers & auth middleware
│   ├── error/                  # Custom ResponseError class
│   ├── middleware/             # Global error-handling middleware
│   ├── model/                  # Request/response DTOs & pagination types
│   ├── route/                  # Public & authenticated API routers
│   ├── service/                # Business logic layer
│   ├── type/                   # Extended Express request types
│   ├── validation/             # Zod schemas & validation helpers
│   └── main.ts                 # Application entry point (port 5000)
├── test/                       # Jest + Supertest integration tests
├── manual-test.http            # HTTP client requests for manual testing
├── package.json
└── tsconfig.json
```

---

## Getting Started

### Prerequisites

- **Node.js** `>= 18`
- **PostgreSQL** running locally or remotely

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/IkkyKun10/management-api.git
   cd management-api
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**

   Create a `.env` file in the project root:
   ```env
   DATABASE_URL="postgresql://postgres:your_password@localhost:5432/your_db_name?schema=public"
   ```

4. **Run database migrations & generate Prisma client**
   ```bash
   npx prisma migrate dev
   npx prisma generate
   ```

5. **Build and start the server**
   ```bash
   npm run build
   npm run start-dev
   ```

   The server will start at `http://localhost:5000`.

---

## API Endpoints

Authenticated routes require the `X-API-TOKEN` header obtained from `POST /api/users/login`.

### User API — [Full Docs](doc/user.md)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/users` | Public | Register a new user |
| `POST` | `/api/users/login` | Public | Authenticate user & obtain token |
| `GET` | `/api/users/current` | `X-API-TOKEN` | Get current user profile |
| `PATCH` | `/api/users/current` | `X-API-TOKEN` | Update current user profile |
| `DELETE` | `/api/users/current` | `X-API-TOKEN` | Logout & invalidate token |

### Contact API — [Full Docs](doc/contact.md)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/contacts` | `X-API-TOKEN` | Create a new contact |
| `GET` | `/api/contacts` | `X-API-TOKEN` | Search contacts with pagination |
| `GET` | `/api/contacts/:contactId` | `X-API-TOKEN` | Get a contact by ID |
| `PUT` | `/api/contacts/:contactId` | `X-API-TOKEN` | Update a contact by ID |
| `DELETE` | `/api/contacts/:contactId` | `X-API-TOKEN` | Delete a contact by ID |

### Address API — [Full Docs](doc/address.md)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/contacts/:contactId/addresses` | `X-API-TOKEN` | Add an address to a contact |
| `GET` | `/api/contacts/:contactId/addresses` | `X-API-TOKEN` | List all addresses for a contact |
| `GET` | `/api/contacts/:contactId/addresses/:addressId` | `X-API-TOKEN` | Get a specific address |
| `PUT` | `/api/contacts/:contactId/addresses/:addressId` | `X-API-TOKEN` | Update a specific address |
| `DELETE` | `/api/contacts/:contactId/addresses/:addressId` | `X-API-TOKEN` | Delete a specific address |

> **Tip:** You can also use [`manual-test.http`](manual-test.http) with VS Code REST Client or IntelliJ HTTP Client to test endpoints interactively.

---

## Available Scripts

| Script | Command | Description |
| :--- | :--- | :--- |
| `npm run build` | `tsc` | Compile TypeScript into `dist/` |
| `npm run start-dev` | `node dist/main.js` | Run the compiled server |
| `npm run migrate-dev` | `npx prisma migrate dev` | Run Prisma migrations in development |
| `npm run generate` | `npx prisma generate` | Generate Prisma Client |
| `npm test` | `jest --runInBand` | Run integration tests sequentially |

---

## Testing

Run the Jest integration test suite:

```bash
npm test
```

> Make sure your PostgreSQL database is running and `DATABASE_URL` in `.env` is configured before executing tests.

---

## License

This project is licensed under the **ISC** License.
