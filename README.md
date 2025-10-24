# Debt Collection Orchestration Engine (DCOE)

A NestJS-based service for managing and orchestrating debt collection cases.

## Features

- Case data ingestion from multiple banks
- Automated case assignment based on configurable rules
- JWT-based authentication with role-based access control
- Case status management and audit trail
- Analytics dashboard with caching
- Docker support for easy deployment

## Tech Stack

- Node.js with NestJS framework
- PostgreSQL database
- Redis for caching
- JWT for authentication
- Docker & Docker Compose
- Jest for testing

## Prerequisites

- Node.js 18+
- Docker and Docker Compose
- npm or yarn

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd dcoe
```

2. Install dependencies:
```bash
npm install
```

## Configuration

Environment variables can be configured in the `.env` file or through Docker Compose:

- `DATABASE_HOST`: PostgreSQL host
- `DATABASE_PORT`: PostgreSQL port
- `DATABASE_USER`: PostgreSQL username
- `DATABASE_PASSWORD`: PostgreSQL password
- `DATABASE_NAME`: PostgreSQL database name
- `REDIS_HOST`: Redis host
- `REDIS_PORT`: Redis port
- `JWT_SECRET`: Secret key for JWT tokens

## Running the Application

### Using Docker Compose (Recommended)

```bash
docker-compose up
```

This will start:
- The NestJS application on port 3000
- PostgreSQL database on port 5432
- Redis on port 6379

### Development Mode

```bash
# development
npm run start

# watch mode
npm run start:dev

# production mode
npm run start:prod
```

## Testing

```bash
# unit tests
npm run test

# e2e tests
npm run test:e2e

# test coverage
npm run test:cov
```

## API Documentation

Once the application is running, visit http://localhost:3000/api to access the Swagger API documentation.

### Main Endpoints

- `POST /auth/login` - User login
- `POST /cases/upload` - Upload debt cases
- `GET /cases` - Get cases by agent
- `PUT /cases/:id/update-status` - Update case status
- `GET /analytics/summary` - Get analytics summary

## Docker Support

The application includes a Dockerfile and docker-compose.yml for easy deployment:

```bash
# Build and start all services
docker-compose up --build

# Stop all services
docker-compose down

# Remove all containers and volumes
docker-compose down -v
```