# Zomato Microservices Backend

A food ordering backend built with **Node.js**, **Express 5** (CommonJS), **PostgreSQL** (`pg`), **MongoDB** (`Mongoose`), **RabbitMQ** (`amqplib`), **JWT**, and an **API Gateway** (`http-proxy-middleware`).

The project intentionally focuses on two core business services behind a single API Gateway, demonstrating clean database-per-service ownership and asynchronous event-driven communication.

---

## Architecture

```text
                    Client / Postman
                          |
                          v
                   API Gateway
                     :4000
                    /     \
                   /       \
                  v         v
       User Order Service   Restaurant Service
             :5001                :5002
                |                    |
                v                    v
           PostgreSQL             MongoDB
                |
                v
             RabbitMQ
          (order_events)
                |
                v
       Restaurant Service
```

```mermaid
flowchart LR
  Client["Client / Postman"] --> GW["API Gateway (:4000)"]
  GW -->|/api/auth, /api/orders| UOS["User Order Service (:5001)"]
  GW -->|/api/restaurants| RS["Restaurant Service (:5002)"]
  UOS -->|pg Pool| PG[("PostgreSQL (zomato_users)")]
  RS -->|Mongoose| MG[("MongoDB (zomato_restaurants)")]
  UOS -->|Publish order.created / order.cancelled| RMQ["RabbitMQ Queue: order_events"]
  RMQ -->|Consume| RS
```

---

## Services Overview

| Service | Port | Database | Responsibilities |
| --- | --- | --- | --- |
| **API Gateway** (`api-gateway`) | `4000` | None | Routes `/api/auth`, `/api/orders`, and `/api/restaurants` to upstream services |
| **User Order Service** (`services/user-order-service`) | `5001` | PostgreSQL (`zomato_users`) | User registration/login (JWT + bcryptjs), order creation, retrieval, cancellation, publishing order events |
| **Restaurant Service** (`services/restaurant-service`) | `5002` | MongoDB (`zomato_restaurants`) | Restaurant & menu food CRUD, consuming `order_events` from RabbitMQ |

> **Scope note:** No frontend, Docker, Payment Service, Delivery Service, Notification Service, or ORM (Sequelize/Prisma) is used. PostgreSQL queries use `pg` `Pool` directly.

---

## Project Structure

```text
Zomato_services/
├── .gitignore
├── README.md
├── api-gateway/
│   ├── .env.example
│   ├── package.json
│   └── src/
│       └── server.js
└── services/
    ├── user-order-service/
    │   ├── .env.example
    │   ├── package.json
    │   └── src/
    │       ├── config/db.js
    │       ├── controllers/
    │       │   ├── authController.js
    │       │   └── orderController.js
    │       ├── middleware/auth.js
    │       ├── rabbitmq/
    │       │   ├── connection.js
    │       │   └── publisher.js
    │       ├── routes/
    │       │   ├── authRoutes.js
    │       │   └── orderRoutes.js
    │       └── server.js
    └── restaurant-service/
        ├── .env.example
        ├── package.json
        └── src/
            ├── config/db.js
            ├── controllers/
            │   ├── foodController.js
            │   └── restaurantController.js
            ├── models/
            │   ├── Food.js
            │   └── Restaurant.js
            ├── rabbitmq/
            │   ├── connection.js
            │   └── consumer.js
            ├── routes/
            │   ├── foodRoutes.js
            │   └── restaurantRoutes.js
            └── server.js
```

---

## Database Ownership & Messaging

- **User Order Service** owns PostgreSQL (`users` and `orders` tables, auto-created on startup via `CREATE TABLE IF NOT EXISTS`).
- **Restaurant Service** owns MongoDB (`restaurants` and `foods` collections).
- Services never query each other's databases directly. Order lifecycle updates (`order.created` and `order.cancelled`) are sent asynchronously through the durable RabbitMQ queue `order_events`.

---

## Prerequisites

Install locally (Docker is **not** used):

- **Node.js** (v18+ / v22+ recommended)
- **PostgreSQL** (running on port `5432`)
- **MongoDB** (running on port `27017`)
- **RabbitMQ** (local `amqp://localhost:5672` or a hosted `amqps://...` instance such as CloudAMQP)

---

## Setup & Running Locally

### 1. Create the PostgreSQL Database

```sql
CREATE DATABASE zomato_users;
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env` in each service folder and fill in your credentials:

```powershell
Copy-Item api-gateway\.env.example api-gateway\.env
Copy-Item services\user-order-service\.env.example services\user-order-service\.env
Copy-Item services\restaurant-service\.env.example services\restaurant-service\.env
```

| Folder | Variables |
| --- | --- |
| `api-gateway/.env` | `PORT`, `USER_ORDER_SERVICE_URL`, `RESTAURANT_SERVICE_URL` |
| `services/user-order-service/.env` | `PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `JWT_SECRET`, `RABBITMQ_URL` |
| `services/restaurant-service/.env` | `PORT`, `MONGO_URI`, `RABBITMQ_URL` |

### 3. Install Dependencies

```bash
cd services/user-order-service && npm install
cd ../restaurant-service && npm install
cd ../../api-gateway && npm install
```

### 4. Start Services (in Order)

Ensure PostgreSQL, MongoDB, and RabbitMQ are running first, then start each Node service in its own terminal:

```bash
# Terminal 1 — User Order Service (:5001)
cd services/user-order-service
npm run dev

# Terminal 2 — Restaurant Service (:5002)
cd services/restaurant-service
npm run dev

# Terminal 3 — API Gateway (:4000)
cd api-gateway
npm run dev
```

Expected startup output:
- **User Order Service:** `PostgreSQL connected` -> `PostgreSQL tables ready` -> `User Order Service connected to RabbitMQ` -> `User Order Service running on port 5001`
- **Restaurant Service:** `MongoDB connected` -> `Restaurant Service connected to RabbitMQ` -> `Restaurant Service listening for order events` -> `Restaurant Service running on port 5002`
- **API Gateway:** `API Gateway running on port 4000`

---

## API Reference (via Gateway `http://localhost:4000`)

### Health Checks

| Service | Endpoint | Expected |
| --- | --- | --- |
| API Gateway | `GET http://localhost:4000/health` | `{"service":"api-gateway","status":"OK"}` |
| User Order Service | `GET http://localhost:5001/health` | `{"service":"user-order-service","status":"OK"}` |
| Restaurant Service | `GET http://localhost:5002/health` | `{"service":"restaurant-service","status":"OK"}` |

### Auth & Orders (User Order Service)

| Method | Endpoint | Auth | Body / Notes |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | `{ "name", "email", "password" }` |
| `POST` | `/api/auth/login` | Public | `{ "email", "password" }` -> returns JWT `token` |
| `POST` | `/api/orders` | Bearer JWT | `{ "restaurantId", "items": [{ "foodId", "name", "price", "quantity" }], "totalAmount", "deliveryAddress" }` |
| `GET` | `/api/orders` | Bearer JWT | Lists all orders for the logged-in user |
| `GET` | `/api/orders/:id` | Bearer JWT | Returns a single order owned by the logged-in user |
| `PATCH` | `/api/orders/:id/cancel` | Bearer JWT | Cancels a `PLACED` order and emits `order.cancelled` |

### Restaurants & Menu (Restaurant Service)

| Method | Endpoint | Auth | Body / Notes |
| --- | --- | --- | --- |
| `POST` | `/api/restaurants` | Public | `{ "name", "address" }` |
| `GET` | `/api/restaurants` | Public | Lists all restaurants |
| `GET` | `/api/restaurants/:id` | Public | Returns a single restaurant |
| `POST` | `/api/restaurants/:restaurantId/foods` | Public | `{ "name", "price" }` |
| `GET` | `/api/restaurants/:restaurantId/foods` | Public | Lists menu items for a restaurant |

---

## Testing Flow Example

1. Register a user (`POST /api/auth/register`) and log in (`POST /api/auth/login`) to obtain a JWT `token`.
2. Create a restaurant (`POST /api/restaurants`) and note `restaurant._id`.
3. Add a food item (`POST /api/restaurants/<RESTAURANT_ID>/foods`) and note `food._id`.
4. Place an order (`POST /api/orders` with `Authorization: Bearer <token>`).
5. Check the **Restaurant Service** terminal for the consumed RabbitMQ event:

```text
========== RabbitMQ Event ==========
Event: order.created
Order ID: 1
Restaurant ID: <RESTAURANT_ID>
====================================
```

6. Cancel the order (`PATCH /api/orders/1/cancel` with `Authorization: Bearer <token>`) and confirm `order.cancelled` is logged in **Restaurant Service**.
