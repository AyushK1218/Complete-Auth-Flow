# Complete Auth Flow

An Express and MongoDB authentication API that demonstrates email OTP verification and a hybrid access-token/refresh-token session model. Access tokens are short-lived JWTs used for API requests; refresh tokens are longer-lived JWTs kept in an `HttpOnly` cookie and checked against server-side session records.

> **Status:** This repository is a learning project, not a production-ready authentication service. See [Security notes and known limitations](#security-notes-and-known-limitations) before using it with real users.

## Why use two tokens?

A single long-lived bearer token is convenient, but if it is copied or exposed, it can remain usable for a long time. Making every token very short-lived instead can force users to sign in repeatedly. This project separates those jobs:

| Token | Purpose | Lifetime | Storage and use |
| --- | --- | --- | --- |
| Access token | Authorizes API requests | 15 minutes | Returned in the login/refresh JSON response; send as `Authorization: Bearer <token>`. |
| Refresh token | Obtains a replacement access token | 7 days | Set as an `HttpOnly`, `Secure`, `SameSite=Strict` cookie; the browser sends it to the refresh and logout endpoints. |

The access token is brief by design, limiting the time window for a stolen token. The refresh token is not returned in JSON or intended to be read by frontend JavaScript. Its hash is stored in MongoDB with a session record, allowing the server to reject a refresh token after rotation or session revocation. This is a hybrid design: JWTs carry signed identity claims, while MongoDB provides session state and revocation.

## Features

- Account registration with email and username uniqueness checks.
- Six-digit email verification code.
- Password-based login for verified accounts.
- Short-lived access JWT and longer-lived refresh JWT.
- Hashed refresh-token values in per-login session records.
- Refresh-token rotation and per-session or all-session logout.
- Session metadata recording (IP address and user agent).
- MongoDB persistence through Mongoose.

## Architecture

```mermaid
flowchart LR
    Client[Browser or API client]
    Router[Express auth routes]
    Controller[Auth controller]
    User[(MongoDB users)]
    OTP[(MongoDB OTP records)]
    Sessions[(MongoDB sessions)]
    Email[Gmail via Nodemailer]

    Client -->|JSON request| Router
    Router --> Controller
    Controller --> User
    Controller --> OTP
    Controller --> Sessions
    Controller -->|verification code| Email
    Email --> Client
    Controller -->|access token in JSON| Client
    Controller -->|refresh token HttpOnly cookie| Client
```

### Request and token flow

1. **Register:** `POST /api/auth/register` creates an unverified user, generates a six-digit code, stores its SHA-256 hash in an OTP record, and attempts to email the code.
2. **Verify:** `POST /api/auth/verify-email` hashes the submitted code and looks for a matching email/hash record. On a match, it marks the user verified and removes that user's OTP records.
3. **Login:** `POST /api/auth/login` checks the account and password, creates a session containing a hash of the refresh token and request metadata, then returns an access token and sets the refresh-token cookie.
4. **Call protected API:** Send the access token in the `Authorization` header. The included `GET /api/auth/get-me` endpoint verifies the JWT and returns the account's username and email.
5. **Refresh:** `GET /api/auth/refresh-token` reads the refresh cookie, verifies the JWT and its matching non-revoked session record, rotates the refresh token, updates the stored hash, and returns a fresh access token.
6. **Sign out:** `GET /api/auth/logout` revokes the session matching the refresh cookie. `GET /api/auth/logout-all` revokes all non-revoked sessions for the user represented by that cookie.

## Project structure

```text
.
├── server.js                    # Starts the API and connects to MongoDB
├── package.json                 # Dependencies and Bun development script
└── src/
    ├── app.js                   # Express middleware and route mounting
    ├── config/
    │   ├── config.js            # Loads and validates environment variables
    │   └── database.js          # Mongoose connection
    ├── controllers/
    │   └── auth.controller.js   # Registration, verification, login, refresh, logout
    ├── models/
    │   ├── user.model.js        # User schema
    │   ├── otp.model.js         # Hashed OTP records
    │   └── session.model.js     # Hashed refresh tokens and session metadata
    ├── routes/
    │   └── auth.routes.js       # /api/auth endpoint definitions
    ├── services/
    │   └── email.service.js     # Nodemailer/Gmail transport
    └── utils/
        └── utils.js             # OTP generation and email HTML
```

## Requirements

- [Bun](https://bun.sh/) (the repository includes `bun.lock` and a Bun `dev` script).
- MongoDB, either a local instance or a MongoDB Atlas connection string.
- A Gmail account configured to send mail with a Google app password.

## Setup

1. Install dependencies:

   ```sh
   bun install
   ```

2. Create a `.env` file in the project root:

   ```dotenv
   MONGO_URI=mongodb://127.0.0.1:27017/complete-auth-flow
   JWT_SECRET=replace-with-a-long-random-secret
   EMAIL_USER=your-sender@gmail.com
   EMAIL_APP_PASSWORD=your-google-app-password
   ```

   `JWT_SECRET` signs both token types. Use a unique, high-entropy secret and do not commit `.env`. For Gmail, use an app password rather than your account password.

3. Start the API:

   ```sh
   bun run dev
   ```

   The server listens on `http://localhost:3000` and initiates a MongoDB connection. The current startup code does not wait for the connection to finish before starting the HTTP listener.

The current cookie is configured with `secure: true`, so use HTTPS for browser-based refresh and logout flows. The plain-HTTP `curl` examples illustrate request shapes; to exercise the cookie flow, run the API over HTTPS or use an appropriately isolated local-development cookie setting.

## API reference

All routes are mounted at `/api/auth`. Request and response bodies use JSON unless noted. The API does not currently include a dedicated health-check endpoint.

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/register` | Create an unverified account and send an OTP. |
| `POST` | `/verify-email` | Verify an account using its email and OTP. |
| `POST` | `/login` | Authenticate a verified account; returns an access token and sets the refresh cookie. |
| `GET` | `/get-me` | Verify an access token and return the current user's basic profile. |
| `GET` | `/refresh-token` | Rotate the refresh token and return a new access token. |
| `GET` | `/logout` | Revoke the current refresh-token session and clear its cookie. |
| `GET` | `/logout-all` | Revoke all refresh-token sessions for the current user and clear its cookie. |

### Example: register and verify

```sh
curl -i http://localhost:3000/api/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"username":"sam","email":"sam@example.com","password":"example-password"}'
```

The verification code is sent by email. Submit it with the same email address:

```sh
curl -i http://localhost:3000/api/auth/verify-email \
  -H 'Content-Type: application/json' \
  -d '{"email":"sam@example.com","otp":"123456"}'
```

### Example: login and access a protected endpoint

Save the refresh cookie in a cookie jar; retain the access token from the JSON response:

```sh
curl -i -c cookies.txt http://localhost:3000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"sam@example.com","password":"example-password"}'
```

```sh
curl -i http://localhost:3000/api/auth/get-me \
  -H 'Authorization: Bearer <access-token>'
```

### Example: refresh and logout

The cookie jar sends the refresh cookie to the refresh endpoint and stores its rotated replacement:

```sh
curl -i -b cookies.txt -c cookies.txt \
  http://localhost:3000/api/auth/refresh-token
```

Log out of the session represented by the cookie:

```sh
curl -i -b cookies.txt -c cookies.txt \
  http://localhost:3000/api/auth/logout
```

Responses include a `message` field. Successful login and refresh responses also include `accessToken`. Common failure responses include duplicate registration (`409`), invalid credentials or unverified email (`401`), and invalid OTP (`400`). Refresh and logout return status `400` for an invalid session, while an invalid refresh session currently returns status `200` with an error message.

## Data model overview

- **User:** username, email, password hash, verification status, and Mongoose timestamps.
- **OTP:** email, owning user ID, OTP hash, and timestamps.
- **Session:** owning user ID, refresh-token hash, IP, user agent, revocation flag, and timestamps.

Raw OTPs and refresh tokens are not stored in their respective MongoDB documents. The user's password is currently stored as a SHA-256 digest; this is not a suitable password-storage scheme for production (see below).

## Development and tests

Run the development server with Bun's watch mode:

```sh
bun run dev
```

There are no project tests configured yet. The `test` script in `package.json` is a placeholder that exits with an error.

## Security notes and known limitations

This implementation is an educational starting point. In particular:

- **Passwords:** plain SHA-256 is fast and unsalted. Replace it with a password-hashing algorithm designed for credentials, such as Argon2id or bcrypt, with appropriate parameters.
- **OTP lifecycle:** OTP generation uses `Math.random()`, and OTP records have timestamps but verification does not enforce expiration, attempt limits, or rate limits. Use a cryptographically secure generator and enforce expiry and abuse controls.
- **Access-token revocation:** access tokens are stateless and remain usable until their 15-minute expiry, even after logout. Session revocation currently blocks refresh-token use, not already issued access tokens.
- **Session claims:** the login access token includes a `sessionId`; a refreshed access token currently does not. The `get-me` handler validates the JWT but does not check the session record or revoked state. Add consistent claims and authorization checks if immediate session revocation is required.
- **Email delivery errors:** the email helper logs and swallows send failures, so registration can succeed even when delivery fails. Its sender address references `config.GOOGLE_USER`, which is not currently defined; confirm/fix the sender configuration before relying on verification emails.
- **HTTP methods and validation:** logout and refresh operations are currently exposed as `GET`; use non-safe methods for state changes and add request validation, rate limiting, CSRF protections as appropriate to the client setup, and consistent error handling before production.
- **Cookie deployment:** the refresh cookie is `Secure` and `SameSite=Strict`. Review cookie and CORS/CSRF settings for the intended frontend origin and deployment topology; do not weaken cookie protection casually.
- **JWT configuration:** access and refresh tokens use the same signing secret and do not currently use separate token-type validation. Consider separate keys or explicit token-purpose claims and validation.
- **Transport and secrets:** serve authentication traffic only over HTTPS, keep secrets out of source control, and rotate exposed credentials immediately.

These are implementation details and follow-up areas, not guarantees provided by the API.
