# Student Cafe - Mini Practical

A simple project demonstrating **Monolith vs Microservices** architecture patterns.

## What's This?

This project shows the same Student Cafe application built in two ways:
- **Monolith**: One big application doing everything
- **Microservices**: Split into smaller, independent services

## Quick Start

```bash
# Start everything
docker-compose up -d

# Check if running
docker ps
```

## What's Running?

### Monolith Application
- **URL**: http://localhost:8088
- **What it does**: Handles users, menu, and orders in one app

### Microservices (through API Gateway)
- **URL**: http://localhost:8084
- **Services**: 
  - User Service (manages users)
  - Menu Service (manages food items)
  - Order Service (manages orders)
  - API Gateway (routes requests)

## Quick Test

```bash
# Test Monolith - Get menu
curl http://localhost:8088/api/menu

# Test Microservices - Get menu
curl http://localhost:8084/api/menu

# Create a user (Monolith)
curl -X POST http://localhost:8088/api/users \
  -H "Content-Type: application/json" \
  -d '{"name": "John", "email": "john@test.com"}'

# Create a user (Microservices)
curl -X POST http://localhost:8084/api/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice", "email": "alice@test.com"}'
```

## Stop Everything

```bash
docker-compose down
```

## Key Learning

- **Monolith**: Simple, everything in one place
- **Microservices**: More complex but scalable, each service independent

Both do the same thing, just structured differently!
