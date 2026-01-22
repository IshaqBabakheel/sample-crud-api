# Sample CRUD API (Laravel + JWT)

A RESTful API built with Laravel using JWT authentication and product management.

## Features
- User registration & login (JWT authentication)
- Protected product APIs
- Repository pattern
- API Resources
- Request validation
- Pagination

## Tech Stack
- Laravel 12.11
- MySQL
- JWT Auth (tymon/jwt-auth)

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/ishaqbabakheel/sample-crud-api.git
cd sample-crud-api

## Istall Dependencies
### composer install

## Enviroment Setup
### copy .env.example .env
### php artisan key:generate
### php artisan jwt:secret

## Database Setup
### php artisan migrate

## API Endpoints
### POST /api/v1/register
### POST /api/v1/login
### POST /api/v1/logout

## Products (JWT Protected)
### POST /api/v1/products
### GET /api/v1/products

## Testing
### Use the included Insomnia collection to test the APIs.



