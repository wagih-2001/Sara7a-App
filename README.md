# Sara7a App

A backend application for sending and receiving anonymous messages. Users can create accounts, verify their email addresses, authenticate securely, manage their profiles, and receive anonymous messages from other people.

The project is built using Node.js, Express.js, MongoDB, Mongoose, JWT, Joi, and other security and email utilities.

## Features

### Authentication

- User Sign Up
- Email confirmation using a 6-digit OTP
- Sign In using email and password
- Forget password
- Reset password using OTP
- Access and refresh token generation
- Password hashing using bcrypt
- Phone number encryption
- Input validation using Joi

---

### User Management

- Get logged-in user profile
- Upload profile picture
- Upload multiple cover pictures
- Protected profile routes using JWT authentication
- Store user profile and account information
- Hide password and OTP data from serialized user responses

---

### Anonymous Messages

- Send an anonymous message to any registered user
- Receive messages without exposing the sender's identity
- Get all received messages
- Get a specific received message
- Delete a received message
- Validate message IDs and content
- Sort received messages by newest first
- Restrict message access and deletion to the message receiver

---

### Email & OTP

- Send OTP emails for account confirmation
- Send OTP emails for password reset
- Verify OTP codes
- Handle OTP expiration and verification attempts
- Email templates for verification messages

---

### Security & Validation

- JWT-based authentication middleware
- Password hashing with bcrypt
- Phone number encryption
- Request validation using Joi
- Login rate limiting
- CORS protection with a configurable whitelist
- Centralized error handling
- Protected user and message operations

---

## Technologies

- Node.js
- Express.js
- JavaScript (ES Modules)
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- Joi
- bcrypt
- argon2
- Nodemailer
- Multer
- dotenv
- express-rate-limit
- CORS

---

## API Routes

All API routes use the `/api/v1` prefix.

### Authentication

Base URL: `/api/v1/auth`

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| POST | `/signup` | Create a new account |
| POST | `/confirm-email` | Confirm email using OTP |
| POST | `/login` | Authenticate a user |
| POST | `/forget-password` | Request a password reset OTP |
| POST | `/reset-password` | Reset password using OTP |

### Users

Base URL: `/api/v1/user`

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/profile` | Get the authenticated user's profile |
| PATCH | `/profile-picture` | Upload a profile picture |
| PATCH | `/cover-pictures` | Upload cover pictures |

### Messages

Base URL: `/api/v1/messages`

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| POST | `/send/:userId` | Send an anonymous message to a user |
| GET | `/received` | Get messages received by the authenticated user |
| GET | `/:messageId` | Get a received message by ID |
| DELETE | `/:messageId` | Delete a received message |

**Note:** Sending an anonymous message does not require authentication. Receiving, viewing, and deleting messages require a valid access token.

---

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB database

### Installation

1. Clone the repository:

```bash
git clone https://github.com/wagih-2001/Sara7a-App.git
```

2. Navigate to the project directory:

```bash
cd Sara7a-App
```

3. Install dependencies:

```bash
npm install
```

4. Create the environment file at `config/dev.env` and add the required configuration.

5. Start the development server:

```bash
npm run dev
```

The development script runs the application with Node.js watch mode. The default application port is `5000`.

---

## Environment Variables

Configure the following variables in `config/dev.env`:

| Variable | Description |
| -------- | ----------- |
| `PORT` | Server port (defaults to 5000) |
| `DB_URI` | MongoDB connection string |
| `SALT_ROUND` | Password hashing cost configuration |
| `ENC_KEY` | Encryption key used for phone numbers |
| `EMAIL_HOST` | SMTP server host |
| `EMAIL_PORT` | SMTP server port |
| `EMAIL_USERNAME` | SMTP account username |
| `EMAIL_PASSWORD` | SMTP account password |
| `ACCESS_TOKEN_USER_SECRET` | User access-token secret |
| `REFRESH_TOKEN_USER_SECRET` | User refresh-token secret |
| `ACCESS_TOKEN_USER_EXPIRES_In` | User access-token expiration |
| `REFRESH_TOKEN_USER_EXPIRES_In` | User refresh-token expiration |
| `ACCESS_TOKEN_ADMIN_SECRET` | Admin access-token secret |
| `REFRESH_TOKEN_ADMIN_SECRET` | Admin refresh-token secret |
| `ACCESS_TOKEN_ADMIN_EXPIRES_In` | Admin access-token expiration |
| `REFRESH_TOKEN_ADMIN_EXPIRES_In` | Admin refresh-token expiration |
| `WHITE_LISTED_URLS` | Comma-separated list of allowed frontend origins |

Use your own credentials and secrets. Do not commit environment files or database credentials to the repository.

---

## Project Structure

```text
Sara7a-App/
├── config/
│   ├── config.service.js
│   └── dev.env
├── src/
│   ├── DB/
│   │   ├── models/
│   │   │   ├── user.model.js
│   │   │   └── message.model.js
│   │   ├── connection.js
│   │   └── database.repository.js
│   ├── Middlewares/
│   │   ├── authentication.middleware.js
│   │   ├── user.upload.middleware.js
│   │   └── validation.middleware.js
│   ├── Modules/
│   │   ├── Auth/
│   │   ├── User/
│   │   └── Messages/
│   ├── Utils/
│   │   ├── core/
│   │   ├── email/
│   │   ├── enums/
│   │   ├── event/
│   │   ├── multer/
│   │   ├── response/
│   │   ├── security/
│   │   └── tokens/
│   └── app.controller.js
├── index.js
├── package.json
└── README.md
```

---

## Author

**Wagih Ahmed**

- GitHub: [wagih-2001](https://github.com/wagih-2001)
- LinkedIn: [Wagih Ahmed](https://www.linkedin.com/in/wagih-ahmed12/)
