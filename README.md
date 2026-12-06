# Blazing Sun MERN Server

The Node.js/Express back end for the Blazing Sun MERN app. It provides a REST API for user accounts, covering sign-up with email activation, JWT sign-in, Google login, password reset and profile updates. It stores data in MongoDB and runs a Socket.IO server for real-time room-based chat.

## Features

- Sign-up with request validation and an email activation link (JWT-signed)
- Sign-in that returns a JWT, and Google sign-in through `google-auth-library`
- Forgot-password and reset-password flow by email
- Authenticated profile read and update, with separate endpoints for email, username and password changes. Email changes are confirmed by email.
- Admin-only user update guarded by role middleware
- Handlebars email templates (activation, password reset, email change) sent with Nodemailer
- Socket.IO chat: join rooms, broadcast messages, delivery acknowledgements, join/leave notices
- Request logging with Morgan, and CORS enabled

## Tech stack

- Node.js, Express 4
- MongoDB with Mongoose
- JSON Web Tokens (`jsonwebtoken`, `express-jwt`)
- express-validator
- Socket.IO 2
- Nodemailer + `nodemailer-express-handlebars`

## API

All routes are mounted under `/api`.

| Method | Path | Description |
| ------ | ---- | ----------- |
| POST | `/singup` | Register and send the activation email |
| POST | `/account-activation` | Activate an account from its token |
| POST | `/signin` | Sign in and receive a JWT |
| POST | `/google-login` | Sign in with a Google ID token |
| PUT | `/forgot-password` | Send a password reset email |
| PUT | `/reset-password` | Set a new password from the reset token |
| POST | `/email-change-verification` | Confirm an email change |
| GET | `/user/:id` | Read a profile (auth) |
| PUT | `/user/update` | Update a profile (auth) |
| PUT | `/user/update/email` | Change email (auth) |
| PUT | `/user/update/username` | Change username (auth) |
| PUT | `/user/update/password` | Change password (auth) |
| PUT | `/admin/update` | Update a user (admin) |

## Getting started

```bash
npm install
npm run dev        # nodemon server.js
```

Create a `.env` file in the project root with these variables:

```
NODE_ENV, PORT, CLIENT_URL, DATABASE (MongoDB URI),
JWT_SECRET, JWT_ACCOUNT_ACTIVATION, JWT_ACCOUNT_EDIT_EMAIL,
JWT_RESET_PASSWORD, JWT_RESET2_PASSWORD,
EMAIL_FROM, EMAIL_TO, GMAIL_ID, GMAIL_PASS, GOOGLE_CLIENT_ID
```

Google API credentials go in `credentials.json`. You get this file from the Google Cloud Console.

## Project structure

```
server.js       Express app, MongoDB connection, Socket.IO bootstrap
socket.js       chat event handlers
routes/         auth, user and chat routes
controllers/    auth, user, mail and db logic
models/         Mongoose User and Token schemas
validators/     express-validator rule sets
templates/      Handlebars email templates
```

## License

PolyForm Noncommercial 1.0.0. See [LICENSE](LICENSE).
