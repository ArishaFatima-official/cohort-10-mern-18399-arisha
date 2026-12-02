# cohort-10-mern-18399-arisha
Cohort 10 — MERN (NodeJS+ReactJS) assignment for Arisha Fatima 

# Notes App

A full-stack Notes Application developed as part of the **10Pearls SHINE Internship Program – Cohort 10**.

The application is designed to allow users to securely register, log in, and manage their personal notes. Each user's notes will be associated with their authenticated account to ensure data privacy.

## Project Overview

The Notes App is being developed using a modern full-stack JavaScript architecture with React.js on the frontend, Node.js and Express.js on the backend, and PostgreSQL for database management.

The project focuses on secure authentication, RESTful API development, database integration, error handling, logging, testing, and maintainable software architecture.

## Technologies Used

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3

### Backend
- Node.js
- Express.js
- PostgreSQL
- Neon PostgreSQL
- `pg` – PostgreSQL client
- `bcryptjs` – Password hashing
- `jsonwebtoken` – JWT authentication
- `express-rate-limit` – API rate limiting
- `dotenv` – Environment variable management
- Pino – Application logging

### Testing and Code Quality
- Mocha
- Chai
- Jest
- SonarQube

### Development Tools
- Git
- GitHub
- Postman
- Visual Studio Code

## Project Structure

```text
cohort-10-mern-18399-arisha/
│
├── backend/
│   ├── config/
│   │   ├── db.js
│   │   └── initDb.js
│   │
│   ├── controllers/
│   │   └── authController.js
│   │
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   ├── models/
│   │   └── userModel.js
│   │
│   ├── routes/
│   │   └── authRoutes.js
│   │
│   ├── .env.example
│   ├── .gitignore
│   ├── package.json
│   └── server.js
│
├── frontend/
│   └── (Frontend implementation)
│
├── .gitignore
└── README.md
```

*The structure will be updated as additional features are implemented.*

## Current Features

### User Authentication
- User registration with name, email, and password.
- User login using email and password.
- Password hashing using bcrypt.
- JWT-based authentication.
- Protected profile endpoint.
- Input validation.
- Duplicate email detection.
- Secure password comparison.
- Authentication error handling.

### Security
- Passwords are stored as hashed values, not plain text.
- JWT tokens are used to authenticate protected requests.
- JWT secret validation during server startup.
- Authentication rate limiting.
- Parameterized SQL queries to help prevent SQL injection.
- Environment variables are used for sensitive configuration.
- Password length validation.

### Database
- PostgreSQL database integration.
- Neon PostgreSQL hosting.
- Users table initialization.
- Notes table initialization.
- Database connection management.

## Getting Started

Follow these instructions to run the backend locally.

### Prerequisites

Make sure you have installed:

- [Node.js](https://nodejs.org/)
- npm (included with Node.js)
- [Git](https://git-scm.com/)
- A PostgreSQL database or Neon account
- [Postman](https://www.postman.com/) (for API testing)

### 1. Clone the Repository

```bash
git clone https://github.com/ArishaFatima-official/cohort-10-mern-18399-arisha.git
```

### 2. Navigate to the Backend

```bash
cd cohort-10-mern-18399-arisha/backend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `backend` folder.

Use the following configuration:

```env
PORT=5000
DATABASE_URL=your_neon_database_connection_string
JWT_SECRET=your_secure_random_secret_at_least_32_characters
```

Replace the database URL with your actual Neon PostgreSQL connection string.

Generate a strong, random JWT secret. Do not use the example value from `.env.example` as your actual secret.

**Important:** Never commit your `.env` file or expose your database credentials and JWT secret.

### 5. Run the Backend

For development:

```bash
npm run dev
```

For normal execution:

```bash
npm start
```

If the setup is successful, the backend will initialize the database and start the server on:

```text
http://localhost:5000
```

### 6. Verify the Server

Open the following URL in your browser:

```text
http://localhost:5000/
```

Expected response:

```text
Notes App Backend is running!
```

## API Documentation

Base URL:

```text
http://localhost:5000
```

### Authentication Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/auth/signup` | Register a new user | Public |
| POST | `/api/auth/login` | Log in an existing user | Public |
| GET | `/api/auth/profile` | Retrieve authenticated user's profile | Protected |

### 1. User Registration

**Endpoint:**

```http
POST /api/auth/signup
```

**Request Body:**

```json
{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "Password123"
}
```

**Success Response:** `201 Created`

Registers a new user and returns their account information.

### 2. User Login

**Endpoint:**

```http
POST /api/auth/login
```

**Request Body:**

```json
{
    "email": "john@example.com",
    "password": "Password123"
}
```

**Success Response:** `200 OK`

Returns a JWT token that can be used to access protected endpoints.

### 3. Get User Profile

**Endpoint:**

```http
GET /api/auth/profile
```

**Authorization Header:**

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

**Success Response:** `200 OK`

Returns the authenticated user's profile information.

## Error Handling

The API uses appropriate HTTP status codes to communicate errors.

| Status Code | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Resource created successfully |
| 400 | Invalid request data |
| 401 | Unauthorized or invalid credentials |
| 404 | Resource not found |
| 409 | Duplicate email registration |
| 429 | Too many authentication requests |
| 500 | Internal server error |

## Rate Limiting

Authentication endpoints are protected using `express-rate-limit`.

Current configuration:

- Time window: 15 minutes
- Maximum requests: 10 per IP address
- Applies to signup and login endpoints.
- Returns HTTP `429 Too Many Requests` when the limit is exceeded.

## Database Design

The application uses PostgreSQL with two main tables.

### Users Table

Stores registered user information.

| Column | Description |
|---|---|
| id | Unique user identifier |
| name | User's name |
| email | User's unique email address |
| password | Hashed password |
| created_at | Account creation timestamp |

### Notes Table

Stores notes associated with users.

The planned relationship is:

- Each note belongs to a user.
- A user can have multiple notes.
- Notes are associated with users through a foreign key.

## Known Limitations

- Email ownership is not currently verified during registration. A user can register with an email address without proving ownership.
- The frontend implementation and complete notes management functionality are still under development.
- Server-side logout and token revocation are not currently implemented.

## Planned Features

The following features are planned for subsequent development:

- React-based frontend.
- User signup and login interface.
- User logout functionality.
- Notes creation.
- Notes editing and deletion.
- Rich text note editor.
- Notes dashboard.
- Search and organization of notes.
- User-specific notes access.
- Application logging using Pino.
- Backend testing using Mocha and Chai.
- Frontend testing using Jest.
- Code quality analysis using SonarQube.

## Security Considerations

- Never store plain-text passwords.
- Never expose database credentials or JWT secrets.
- Use strong JWT secrets in runtime configuration.
- Validate incoming request data.
- Use parameterized database queries.
- Protect private endpoints using authentication middleware.
- Apply rate limiting to sensitive authentication endpoints.

## Version Control and Contribution

This project follows a feature-based Git workflow.

Branch naming conventions:

```text
main
develop
feature/backend/<feature-name>
feature/frontend/<feature-name>
bugfix/backend/<feature-name>
bugfix/frontend/<feature-name>
```

Changes are developed in feature branches and submitted through Pull Requests for review.

## Internship Information

**Program:** 10Pearls SHINE Internship Program

**Cohort:** 10

**Track:** Java Full-Stack Development

**Project:** Notes App

**Organization:** 10Pearls

---

Developed as part of the 10Pearls SHINE Internship Program.
