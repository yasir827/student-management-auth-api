# Student Management System API

A RESTful Student Management System built with Node.js, Express.js, and MongoDB. The project includes JWT-based authentication, email OTP verification, and complete CRUD operations for managing student records.

## Features

* User Registration
* User Login
* Email OTP Verification
* JWT Authentication
* Add Student
* View Students
* Update Student
* Delete Student
* Protected REST APIs
* MongoDB Database Integration

## Tech Stack

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT
* bcryptjs
* Nodemailer
* dotenv

## API Endpoints

### Authentication

* POST `/api/auth/register`
* POST `/api/auth/login`
* POST `/api/auth/send-otp`
* POST `/api/auth/verify-otp`

### Student Management

* POST `/api/students`
* GET `/api/students`
* PUT `/api/students/:id`
* DELETE `/api/students/:id`

This project demonstrates backend development concepts including REST API design, authentication, authorization, database integration, and CRUD operations using the MERN backend stack.
