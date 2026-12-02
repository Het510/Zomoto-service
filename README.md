# Zomato Microservices Backend

A food delivery backend built using **Node.js, Express.js, and Microservices Architecture**. The project consists of an API Gateway and three independent backend services for user authentication, order management, restaurant management, and rider operations.

The project demonstrates service separation, independent databases, JWT authentication, API Gateway routing, and asynchronous communication using RabbitMQ.

---

## 📌 Project Overview

This project follows a microservices architecture where each service handles a specific business responsibility.

Instead of building one large backend application, the system is divided into smaller, independent services that communicate with each other.

## 🏗️ Architecture

```text
                       Client / Postman
                              |
                              |
                              v
                       API Gateway
                         :4000
                              |
             +----------------+----------------+
             |                |                |
             v                v                v
      User & Order       Restaurant       Rider Service
        Service           Service             :5003
         :5001              :5002
             |                |                 |
             v                v                 v
        PostgreSQL         MongoDB            MongoDB
             |                |                 |
             +----------------+-----------------+
                              |
                              v
                           RabbitMQ
```

---

## 🚀 Services

| Service | Port | Responsibility |
|---|---:|---|
| API Gateway | 4000 | Central entry point for API requests |
| User & Order Service | 5001 | User registration, login, JWT authentication and order management |
| Restaurant Service | 5002 | Restaurant and food management |
| Rider Service | 5003 | Rider management and order assignments |

### 1. API Gateway

- Handles incoming client requests.
- Routes authentication requests.
- Routes order requests.
- Routes restaurant requests.
- Uses HTTP Proxy Middleware.

### 2. User & Order Service

- User registration.
- User login.
- JWT authentication.
- Create orders.
- Get all user orders.
- Get individual orders.
- Cancel orders.
- Publish order events through RabbitMQ.

**Database:** PostgreSQL

### 3. Restaurant Service

- Create restaurants.
- Get all restaurants.
- Get restaurant details.
- Add food to restaurants.
- Get restaurant food.
- Consume order events through RabbitMQ.

**Database:** MongoDB

### 4. Rider Service

- Rider management.
- Order assignments.
- Independent backend service.

**Database:** MongoDB

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | NoSQL database |
| Mongoose | MongoDB ODM |
| PostgreSQL | Relational database |
| pg | PostgreSQL connection |
| RabbitMQ | Asynchronous communication |
| JWT | Authentication |
| bcryptjs | Password hashing |
| HTTP Proxy Middleware | API Gateway routing |
| dotenv | Environment configuration |
| CORS | Cross-Origin Resource Sharing |

---

## 📁 Project Structure

```text
zometo-microservices/
│
├── api-gateway/
│   ├── src/
│   │   └── server.js
│   ├── .env
│   └── package.json
│
├── services/
│   │
│   ├── user-order-service/
│   │   ├── src/
│   │   │   ├── config/
│   │   │   │   └── db.js
│   │   │   │
│   │   │   ├── middleware/
│   │   │   │   └── auth.js
│   │   │   │
│   │   │   ├── rabbitmq/
│   │   │   │   ├── connection.js
│   │   │   │   └── publisher.js
│   │   │   │
│   │   │   ├── controllers/
│   │   │   │   ├── authController.js
│   │   │   │   └── orderController.js
│   │   │   │
│   │   │   ├── routes/
│   │   │   │   ├── authRoutes.js
│   │   │   │   └── orderRoutes.js
│   │   │   │
│   │   │   └── server.js
│   │   │
│   │   ├── .env
│   │   └── package.json
│   │
│   ├── restaurant-service/
│   │   ├── src/
│   │   │   ├── config/
│   │   │   ├── models/
│   │   │   ├── controllers/
│   │   │   ├── routes/
│   │   │   ├── rabbitmq/
│   │   │   └── server.js
│   │   │
│   │   ├── .env
│   │   └── package.json
│   │
│   └── rider-service/
│       ├── src/
│       ├── .env
│       └── package.json
│
├── .gitignore
└── README.md
```

---

## ⚙️ Prerequisites

Install the following before running the project:

- Node.js 18 or later
- npm
- MongoDB
- PostgreSQL
- RabbitMQ
- Postman (for API testing)

Check Node.js:

```bash
node -v
```

Check npm:

```bash
npm -v
```

---

## 🔐 Environment Configuration

Create a `.env` file inside each service directory.

### 1. API Gateway

`api-gateway/.env`

```env
PORT=4000

USER_ORDER_SERVICE_URL=http://localhost:5001

RESTAURANT_SERVICE_URL=http://localhost:5002
```

### 2. User & Order Service

`services/user-order-service/.env`

```env
PORT=5001

DB_NAME=zomato_users
DB_USER=postgres
DB_PASSWORD=your_postgres_password
DB_HOST=localhost
DB_PORT=5432

JWT_SECRET=your_secret_key

RABBITMQ_URL=amqp://localhost:5672
```

### 3. Restaurant Service

`services/restaurant-service/.env`

```env
PORT=5002

MONGO_URI=mongodb://localhost:27017/zomato_restaurants

RABBITMQ_URL=amqp://localhost:5672
```

### 4. Rider Service

`services/rider-service/.env`

```env
PORT=5003

MONGO_URI=mongodb://localhost:27017/zomato_riders

RABBITMQ_URL=amqp://localhost:5672

JWT_SECRET=change_this_secret
```

**Important:** Replace placeholder passwords and secrets with your actual credentials. Never commit `.env` files to GitHub.

---

## 🗄️ Database Setup

### PostgreSQL

Create the database:

```sql
CREATE DATABASE zomato_users;
```

The User & Order Service manages its database tables.

### MongoDB

The project uses two MongoDB databases:

```text
zomato_restaurants
zomato_riders
```

MongoDB databases are created automatically when data is first inserted.

### RabbitMQ

Default connection URL:

```text
amqp://localhost:5672
```

RabbitMQ is used for asynchronous communication between services.

---

## 📦 Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate into the project:

```bash
cd zometo-microservices
```

Install dependencies separately for each service.

### API Gateway

```bash
cd api-gateway
npm install
```

### User & Order Service

```bash
cd ../services/user-order-service
npm install
```

### Restaurant Service

```bash
cd ../restaurant-service
npm install
```

### Rider Service

```bash
cd ../rider-service
npm install
```

---

## ▶️ Running the Project

First, make sure PostgreSQL, MongoDB, and RabbitMQ are running.

Open separate terminals for each service.

### Terminal 1 — User & Order Service

```bash
cd services/user-order-service
npm run dev
```

Expected output:

```text
PostgreSQL connected
PostgreSQL tables ready
User Order Service connected to RabbitMQ
User Order Service running on port 5001
```

### Terminal 2 — Restaurant Service

```bash
cd services/restaurant-service
npm run dev
```

### Terminal 3 — Rider Service

```bash
cd services/rider-service
npm run dev
```

### Terminal 4 — API Gateway

```bash
cd api-gateway
npm run dev
```

Expected output:

```text
API Gateway running on port 4000
```

---

## 🔄 Communication Between Services

The project uses two communication approaches.

### 1. Synchronous Communication

The API Gateway forwards incoming HTTP requests to the appropriate backend service.

```text
Client
  |
  v
API Gateway
  |
  v
Backend Service
  |
  v
Response
```

### 2. Asynchronous Communication

RabbitMQ is used for event-based communication.

For example, when an order is created:

```text
User & Order Service
        |
        v
    PostgreSQL
        |
        v
    RabbitMQ
        |
        v
 Restaurant Service
```

Order events include:

```text
order.created
order.cancelled
```

The Restaurant Service consumes these events from RabbitMQ.

---

## 🧪 API Testing

Use Postman to test the backend APIs.

All gateway requests use:

```text
http://localhost:4000
```

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Login user |

### Orders

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/orders` | Create an order |
| GET | `/api/orders` | Get user orders |
| GET | `/api/orders/:id` | Get a single order |
| PATCH | `/api/orders/:id/cancel` | Cancel an order |

Protected order endpoints require:

```text
Authorization: Bearer YOUR_JWT_TOKEN
```

### Restaurants

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/restaurants` | Create restaurant |
| GET | `/api/restaurants` | Get all restaurants |
| GET | `/api/restaurants/:id` | Get restaurant details |
| POST | `/api/restaurants/:restaurantId/foods` | Add food |
| GET | `/api/restaurants/:restaurantId/foods` | Get restaurant food |

### Riders

The Rider Service runs directly on port `5003`. All rider routes require a JWT from the User & Order Service login response.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/riders/register` | Register or update the logged-in rider |
| GET | `/api/riders/me` | Get rider profile |
| PATCH | `/api/riders/status` | Set rider status to `ONLINE` or `OFFLINE` |
| GET | `/api/riders/orders/available` | Get available waiting orders |
| POST | `/api/riders/orders/:orderId/accept` | Accept an available order |
| PATCH | `/api/riders/orders/:orderId/complete` | Mark an assigned order as delivered |

Send the token in the request header:

```text
Authorization: Bearer YOUR_JWT_TOKEN
Content-Type: application/json
```

---

## ❤️ Health Checks

Use these endpoints to verify whether services are running.

| Service | Health Check |
|---|---|
| API Gateway | `http://localhost:4000/health` |
| User & Order Service | `http://localhost:5001/health` |
| Restaurant Service | `http://localhost:5002/health` |
| Rider Service | `http://localhost:5003/health` |

Expected response:

```json
{
  "status": "OK"
}
```

---

## 🔒 Database Ownership

Each service manages its own database.

| Service | Database |
|---|---|
| User & Order Service | PostgreSQL |
| Restaurant Service | MongoDB |
| Rider Service | MongoDB |

Services should access their own databases rather than directly accessing another service's database.

---

## 🎯 Learning Objectives

Through this project, the following backend concepts are demonstrated:

- Microservices Architecture
- REST API Development
- Express.js Routing
- API Gateway Pattern
- JWT Authentication
- Password Hashing
- PostgreSQL Integration
- MongoDB Integration
- RabbitMQ Messaging
- Event-Driven Communication
- Service Separation
- Environment Configuration

---

## 👨‍💻 Author

**Jilan Mansuri**

Computer Engineering Student

---

## ⭐ Support

If you find this project useful, consider giving the repository a star on GitHub.
