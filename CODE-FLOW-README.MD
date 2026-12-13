# Backend Application Code Flow

This document explains the step-by-step flow of the backend application, built with Node.js, TypeScript, and Fastify.

---

## 1. Startup

- Application entry points: `src/app.ts` and `src/server.ts`.
- Loads configuration from `src/config/index.ts` using types from `src/types/index.ts`.

## 2. Configuration

- App settings (environment, port, database, JWT, etc.) are defined in `src/types/index.ts`.
- Database configuration is managed in `src/config/database.ts`.

## 3. Middleware

- Middleware for authentication, error handling, rate limiting, logging, and validation are set up in `src/middleware/`.

## 4. Routing

- Routes are organized by modules:
  - Notes: `src/modules/notes/notes.routes.ts`
  - Users: `src/modules/users/users.routes.ts`
- Each route connects to a controller (e.g., `src/modules/notes/notes.controller.ts`).

## 5. Controllers & Services

- Controllers handle HTTP requests, validate input, and call services.
- Services (e.g., `src/modules/notes/notes.service.ts`) contain business logic and interact with the database.

## 6. Database

- Database connection and queries are managed in `src/config/database.ts`.
- Data schemas are defined in `src/schemas/`.

## 7. Plugins

- Plugins for authentication, Redis, and validation are in `src/plugins/`.

## 8. Utilities

- Utility functions (logging, date handling, response formatting) are in `src/utils/`.

## 9. API Documentation

- Swagger/OpenAPI docs are in `src/docs/api.yaml` and `src/docs/swagger.js`.

## 10. Testing

- Tests are organized in `tests/` for unit and integration testing.

## 11. Deployment

- Docker and ecosystem configs (`Dockerfile`, `docker-compose.yml`, `ecosystem.config.js`) support deployment.

---

### Summary

The application initializes, loads configuration, applies middleware, sets up routes, processes requests via controllers/services, interacts with the database, uses plugins/utilities, documents APIs, and supports testing/deployment.
