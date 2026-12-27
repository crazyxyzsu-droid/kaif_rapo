# SecureAuth API

A beginner-friendly REST API for user registration, login, and protected profile access using Node.js, Express, MongoDB, bcrypt, and JWT.

## Features
- Register with name, email, and password
- Login with email and password
- Hash passwords with bcrypt (never store plain-text passwords)
- Issue signed JWT access tokens
- Protect the `/api/auth/me` route with authentication middleware
- Basic request security with Helmet and login rate limiting

## Requirements
- Node.js 18+
- MongoDB local instance or MongoDB Atlas

## Run locally
1. Clone this repository.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and set `MONGODB_URI` and a long random `JWT_SECRET`.
4. Run `npm run dev`.

API base URL: `http://localhost:5000/api/auth`

## Endpoints

| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/register` | No | Create an account |
| POST | `/login` | No | Verify credentials and receive a JWT |
| GET | `/me` | Bearer token | Get the signed-in user's profile |

### Register
```json
{ "name": "Umar", "email": "umar@example.com", "password": "StrongPass123" }
```

### Login
```json
{ "email": "umar@example.com", "password": "StrongPass123" }
```

Send the returned token on protected requests:
`Authorization: Bearer YOUR_TOKEN`

## Authentication flow
1. Registration validates input, hashes the password with bcrypt, and stores the hash in MongoDB.
2. Login finds the user by normalized email and compares the submitted password with the stored hash.
3. On success, the server signs a JWT containing the user's ID. The secret is read from the environment.
4. Authentication middleware checks the Bearer token, verifies its signature and expiry, then loads the user.
5. The protected route returns the profile without the password hash.

## Important security notes
- Never commit your real `.env` file or JWT secret.
- Use HTTPS in production.
- Keep the JWT secret private and rotate it if exposed.
- This demo uses short-lived access tokens and does not implement refresh tokens or password reset.
