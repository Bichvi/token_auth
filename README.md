# JWT Token Authentication

Node.js JWT authentication with Express and MongoDB.

## Features
- JWT token-based authentication
- 30-second token expiration
- Password hashing with bcrypt
- Protected routes with middleware

## Installation
```bash
npm install
```

## Run
```bash
node app.js
```

## API Endpoints
- POST `/api/auth/register` - Register user
- POST `/api/auth/login` - Login (get JWT token)  
- GET `/api/auth/profile` - Get profile (requires JWT token)

WRITTEN BY MR. HUYNH NAM