# User Login API Function Documentation

## Overview
This module provides a function to authenticate user credentials with the backend authentication server.

## Function Details

### `login_user(credentials)`
- **Purpose**: Send user login credentials to authentication server
- **Input**: 
  - `credentials`: Object containing login information (typically username and password)
- **Return Type**: Promise resolving to JSON response containing authentication status and token

### API Request Configuration
- **Endpoint**: `/auth/login`
- **HTTP Method**: POST
- **Content Type**: `application/json`
- **Body**: JSON-stringified credentials

## Request Handling
- Converts credentials to JSON format
- Sends POST request to authentication server
- Throws an error if login is unsuccessful

## Usage Example
```javascript
import { login_user } from './path/to/login-api';

async function handleLogin(username, password) {
    try {
        const loginData = await login_user({ 
            username, 
            password 
        });
        
        // Process successful login
        console.log('Login successful', loginData);
        // Store token, redirect, etc.
    } catch (error) {
        // Handle login failure
        console.error('Login failed:', error.message);
    }
}
```

## Environment Configuration
```
REACT_APP_API_BASE_URL=http://your-auth-server-ip:port
```

## Error Handling
- Throws `Error` with message 'Login failed' if:
  - Server returns non-OK status code
  - Network issues prevent request completion

# User Registration API Function Documentation

## Overview
This module provides a function to send user registration credentials to the backend authentication server.

## Function Details

### `register_user(credentials)`
- **Purpose**: Submit new user registration details to authentication server
- **Input**: 
  - `credentials`: Object containing registration information 
  (typically username, email, password)
- **Return Type**: Promise resolving to JSON response with registration status

### API Request Configuration
- **Endpoint**: `/auth/registration`
- **HTTP Method**: POST
- **Content Type**: `application/json`
- **Body**: JSON-stringified user credentials

## Request Handling
- Converts registration credentials to JSON format
- Sends POST request to registration endpoint
- Throws an error if registration is unsuccessful

## Usage Example
```javascript
import { register_user } from './path/to/registration-api';

async function handleUserRegistration(userData) {
    try {
        const registrationResult = await register_user({
            username: userData.username,
            email: userData.email,
            password: userData.password
        });
        
        // Process successful registration
        console.log('Registration successful', registrationResult);
        // Redirect to login, show success message, etc.
    } catch (error) {
        // Handle registration failure
        console.error('Registration failed:', error.message);
        // Show error to user, etc.
    }
}
```

## Environment Configuration
```
REACT_APP_API_BASE_URL=http://your-backend-server-ip:port
```

## Error Handling
- Throws `Error` with message 'Registration failed' if:
  - Server returns non-OK status code
  - Network issues prevent request completion

# Donation Progress Fetch Function Documentation

## Overview
This module provides a function to retrieve donation progress data from the backend API.

## Function Details

### `get_dono_amount()`
- **Purpose**: Fetch donation progress information
- **Return Type**: Promise resolving to JSON response

### API Request Configuration
- **Endpoint**: `/fetch/progress`
- **HTTP Method**: GET
- **Credentials**: Included (allows sending cookies)
- **Content Type**: `application/json`

## Error Handling
- Throws an error if the API request fails
- Logs detailed error information to console

## Usage Example
```javascript
import { get_dono_amount } from './path/to/api-fetch';

async function displayDonationProgress() {
    try {
        const progressData = await get_dono_amount();
        // Process and display donation progress
        console.log(progressData);
    } catch (error) {
        // Handle fetch error
        console.error('Could not retrieve donation progress');
    }
}
```

## Environment Configuration
```
REACT_APP_API_BASE_URL=https://your-api-domain.com
```

# Sponsor Donation Submission Function 

## Overview 
This module provides a function to submit donor information collected from the sponsor donation form for placement in the BRAVE child database. 

## Function Details

### `submit_sponsor()`
- **Purpose**: Post donation form information into the database 
- **Return Type**: Promise resolving to JSON response

### API Request Configuration
- **Endpoint**: `/sponsor/donate`
- **HTTP Method**: POST
- **Content Type**: `application/json`

## Error Handling
- Throws an error if the API request fails
- Logs detailed error information to console

## Usage Example 
```javascript
import { submit_sponsor } from './sponsorService';

async function processDonation() {
  try {
    // With selected amount
    const result1 = await submit_sponsor({ selectedAmount: 50 });
    console.log('Donation successful:', result1);
    
    // Or with custom amount
    const result2 = await submit_sponsor({ customAmount: 75.50 });
    console.log('Donation successful:', result2);
  } catch (error) {
    console.error('Donation failed:', error);
  }
}
```