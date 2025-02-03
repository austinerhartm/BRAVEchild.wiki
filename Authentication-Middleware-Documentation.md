# JWT Authentication Middleware Documentation

## Overview
This middleware function handles JSON Web Token (JWT) authentication for protected routes, ensuring that only authenticated users can access certain endpoints.

## Middleware Functionality
- Verifies the presence of a JWT token in request cookies
- Validates the token's integrity and payload
- Attaches user information to the request object for subsequent route handlers

## Authentication Process

### Token Retrieval
- Extracts token from request cookies
- Returns `401 Unauthorized` if no token is present

### Token Verification
- Uses `jwt.verify()` to validate the token signature
- Checks the token against the secret key stored in `JWT_SECRET` environment variable
- Ensures the token contains a valid `userId` payload

### User Identification
- If token is valid, extracts `userId`
- Attaches user information to `req.user` object
- Allows the request to proceed to the next middleware/route handler

## Error Handling
- `401 Unauthorized`: No token provided
- `403 Forbidden`: Invalid or expired token
- Logs detailed error information for debugging

## Usage Example
```javascript
import authenticateToken from './path/to/token_auth';

// Protect a route
router.get('/protected-route', authenticateToken, (req, res) => {
    // req.user.id is available here
    // Only accessible with a valid token
});
```

## Security Features
- Token signature verification
- Payload validation
- Prevents unauthorized access
- Provides granular error responses

## Debugging
- Logs received cookies (for development purposes)
- Detailed error logging for token verification failures