# Authentication Routes Documentation

## Overview
This module provides a set of authentication-related routes for user registration, login, logout, email verification, and password reset functionality.

## Dependencies
- `express`: Web application framework
- `bcrypt`: Password hashing
- `jsonwebtoken`: JWT token generation
- `nodemailer`: Email sending
- Custom middleware: `authenticateToken`

## Route Endpoints

### 1. User Registration
- **Endpoint**: `/registration`
- **Method**: `POST`
- **Description**: Register a new user
- **Request Body**:
  - `username`: User's desired username
  - `email`: User's email address
  - `password`: User's password
- **Responses**:
  - `201`: User registered successfully
  - `409`: User already exists
  - `500`: Server error

**Process**:
- Checks if user already exists
- Hashes password using bcrypt
- Generates JWT token
- Sets HTTP-only cookie
- Sends welcome email

### 2. User Login
- **Endpoint**: `/login`
- **Method**: `POST`
- **Description**: Authenticate user and create session
- **Request Body**:
  - `username`: User's username
  - `password`: User's password
- **Responses**:
  - `200`: Login successful, returns token
  - `401`: Invalid credentials
  - `500`: Server error

**Process**:
- Verifies username and password
- Compares hashed password
- Generates JWT token
- Sets HTTP-only cookie

### 3. User Logout
- **Endpoint**: `/logout`
- **Method**: `POST`
- **Description**: Terminate user session
- **Responses**:
  - `200`: Successfully logged out
  - `500`: Server error

**Process**:
- Clears authentication token cookie

### 4. Email Verification Request
- **Endpoint**: `/verify`
- **Method**: `POST`
- **Authentication Required**: Yes
- **Description**: Generate and send email verification OTP
- **Responses**:
  - `200`: Verification OTP sent
  - `404`: User not found
  - `409`: Account already verified
  - `500`: Server error

**Process**:
- Generates 6-digit OTP
- Sets OTP expiration (24 hours)
- Sends OTP via email

### 5. Email Verification Confirmation
- **Endpoint**: `/verify_email`
- **Method**: `POST`
- **Authentication Required**: Yes
- **Description**: Confirm email using OTP
- **Request Body**:
  - `otp`: Verification code
- **Responses**:
  - `200`: Account verified successfully
  - `400`: Invalid or expired OTP
  - `404`: User not found
  - `500`: Server error

**Process**:
- Validates OTP
- Checks OTP expiration
- Marks account as verified

### 6. Authentication Status Check
- **Endpoint**: `/is_auth`
- **Method**: `POST`
- **Authentication Required**: Yes
- **Description**: Check current authentication status
- **Responses**:
  - `200`: User is authenticated
  - `500`: Server error

### 7. Password Reset OTP Request
- **Endpoint**: `/reset_otp`
- **Method**: `POST`
- **Authentication Required**: Yes
- **Description**: Generate and send password reset OTP
- **Request Body**:
  - `email`: User's email
- **Responses**:
  - `200`: Reset OTP sent
  - `400`: Email not found
  - `500`: Server error

**Process**:
- Generates 6-digit reset OTP
- Sets OTP expiration (15 minutes)
- Sends OTP via email

### 8. Password Reset
- **Endpoint**: `/reset_password`
- **Method**: `POST`
- **Authentication Required**: Yes
- **Description**: Reset user password using OTP
- **Request Body**:
  - `email`: User's email
  - `otp`: Reset verification code
  - `newPassword`: New password
- **Responses**:
  - `200`: Password reset successfully
  - `400`: Invalid or expired OTP
  - `404`: User not found
  - `500`: Server error

**Process**:
- Validates reset OTP
- Checks OTP expiration
- Hashes new password
- Updates user password

## Security Features
- Password hashing with bcrypt
- JWT token authentication
- HTTP-only, secure cookies
- OTP-based email and password verification
- Environment-based cookie settings (production vs. development)

## Error Handling
- Comprehensive error responses
- Consistent error message structure
- Appropriate HTTP status codes

## Note
- All routes (except login/registration) require JWT authentication
- Tokens expire after 1 day
- Environment variables control cookie security settings