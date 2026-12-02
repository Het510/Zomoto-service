# Zomato Microservices

A Node.js and Express microservices project for a food delivery application. The project exposes an API Gateway and three backend services.

## Services

| Service | Port | Responsibility |
| --- | --- | --- |
| API Gateway | `4000` | Routes authentication, order, and restaurant requests |
| User & Order Service | `5001` | Authentication and order management |
| Restaurant Service | `5002` | Restaurant and food management |
| Rider Service | `5003` | Rider management and order assignments |

## Technology

- Node.js and Express
- MongoDB with Mongoose
- PostgreSQL
- RabbitMQ
- JSON Web Tokens
- HTTP proxy middleware

## Project Structure

```text
zometo-microservices/
|-- api-gateway/
|   |-- src/
|   `-- package.json
`-- services/
    |-- restaurant-service/
    |-- rider-service/
    `-- user-order-service/
```

## Prerequisites

- Node.js 18 or later
- npm
- MongoDB
- PostgreSQL
- RabbitMQ

## Environment Configuration

Create a `.env` file inside each service directory. Do not commit real credentials or secrets.

The rider service uses:

```env
PORT=5003
MONGO_URI=mongodb://localhost:27017/zomato_riders
RABBITMQ_URL=amqp://localhost
JWT_SECRET=change_this_secret
```

The restaurant service uses `PORT`, `MONGO_URI`, and `RABBITMQ_URL`.

The user and order service uses `PORT`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `RABBITMQ_URL`, and `JWT_SECRET`.

The API gateway uses:

```env
PORT=4000
USER_ORDER_SERVICE_URL=http://localhost:5001
RESTAURANT_SERVICE_URL=http://localhost:5002
```

## Installation

Install dependencies separately in each Node.js application:

```bash
cd api-gateway
npm install

cd ../services/user-order-service
npm install

cd ../restaurant-service
npm install

cd ../rider-service
npm install
```

## Running the Services

Start the infrastructure services, then open a terminal for each application:

```bash
cd api-gateway
npm run dev
```

```bash
cd services/user-order-service
npm run dev
```

```bash
cd services/restaurant-service
npm run dev
```

```bash
cd services/rider-service
npm run dev
```

## Health Checks

- API Gateway: `http://localhost:4000/health`
- User & Order Service: `http://localhost:5001/health`
- Restaurant Service: `http://localhost:5002/health`
- Rider Service: `http://localhost:5003/health`
