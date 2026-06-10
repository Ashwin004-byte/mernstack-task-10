# MERN Task 10 - JWT Authentication System

## Project Overview

This project demonstrates a secure User Authentication System using Node.js, Express.js, MongoDB, bcryptjs, and JSON Web Tokens (JWT).

The application allows users to register, login, receive a JWT token, and access a protected profile route after successful authentication.

---

## Technologies Used

* Node.js
* Express.js
* MongoDB
* Mongoose
* bcryptjs
* jsonwebtoken (JWT)
* dotenv
* cors
* nodemon

---

## Features

### User Registration

* New users can register with name, email, and password.
* Passwords are securely hashed using bcryptjs before storage.

### User Login

* Users can login using email and password.
* Credentials are verified against stored data.

### JWT Authentication

* JWT token is generated after successful login.
* Token contains user information in the payload.
* Token expires after a specified duration.

### Protected Route

* `/profile` route is protected using JWT verification.
* Only authenticated users with a valid token can access the route.

---

## API Endpoints

### Register User

POST `/signup`

Request:

```json
{
  "name": "Ashwin",
  "email": "ashwin@gmail.com",
  "password": "123456"
}
```

### Login User

POST `/login`

Request:

```json
{
  "email": "ashwin@gmail.com",
  "password": "123456"
}
```

Response:

```json
{
  "message": "Login Successful",
  "token": "JWT_TOKEN"
}
```

### Protected Profile Route

GET `/profile`

Headers:

```text
Authorization: JWT_TOKEN
```

Response:

```json
{
  "message": "Profile Access Granted"
}
```

---

## Security Implementations

* Password Hashing using bcryptjs
* JWT Token Generation
* JWT Token Verification
* Protected API Routes
* Secure Authentication Flow

---

## Learning Outcomes

* Implemented user registration and login functionality.
* Learned password hashing using bcryptjs.
* Learned JWT token generation and verification.
* Implemented protected routes.
* Understood authentication and authorization flow in backend applications.

---

## Conclusion

This project successfully implements a secure JWT-based authentication system and demonstrates how modern web applications manage user authentication and protected resources.
