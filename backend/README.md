# Job Portal Backend API Documentation

This is the backend API for the Job Portal application. It provides endpoints for managing users, companies, jobs, and applications.

## Table of Contents
- [Job Portal Backend API Documentation](#job-portal-backend-api-documentation)
  - [Table of Contents](#table-of-contents)
  - [Getting Started](#getting-started)
  - [Project Structure](#project-structure)
  - [API Endpoints](#api-endpoints)
    - [User](#user)
    - [Company](#company)
    - [Job](#job)
    - [Application](#application)
  - [Authentication](#authentication)
  - [Utils](#utils)

---

## Getting Started

1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Set up environment variables:**
   - Create a `.env` file with required variables (e.g., database URI, Cloudinary keys).
3. **Run the server:**
   ```bash
   npm start
   ```

## Project Structure

```
backend/
├── controllers/         # Route handlers for business logic
├── middlewares/         # Authentication, file upload, etc.
├── models/              # Mongoose models
├── routes/              # API route definitions
├── utils/               # Utility functions (Cloudinary, DB, etc.)
├── index.js             # Entry point
├── package.json         # Project metadata and scripts
```

## API Endpoints

### User
- `POST /api/user/register` — Register a new user
- `POST /api/user/login` — User login
- `GET /api/user/profile` — Get user profile (auth required)
- `PUT /api/user/profile` — Update user profile (auth required)

### Company
- `POST /api/company/register` — Register a new company
- `POST /api/company/login` — Company login
- `GET /api/company/profile` — Get company profile (auth required)
- `PUT /api/company/profile` — Update company profile (auth required)

### Job
- `POST /api/job` — Create a new job (company auth required)
- `GET /api/job` — List all jobs
- `GET /api/job/:id` — Get job details
- `PUT /api/job/:id` — Update job (company auth required)
- `DELETE /api/job/:id` — Delete job (company auth required)

### Application
- `POST /api/application` — Apply for a job (user auth required)
- `GET /api/application` — List all applications (admin/company auth required)
- `GET /api/application/:id` — Get application details
- `PUT /api/application/:id` — Update application status (company auth required)

## Authentication
- JWT-based authentication is used for protected routes.
- Use the token returned on login in the `Authorization` header as `Bearer <token>`.

## Utils
- **Cloudinary:** Used for file uploads (see `utils/cloudinary.js`).
- **Database:** MongoDB connection via Mongoose (see `utils/db.js`).

---

For detailed request/response formats, refer to the controller and route files.
