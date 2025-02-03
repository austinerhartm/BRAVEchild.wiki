# Database Configuration Documentation

## Overview
This module sets up a MySQL database connection pool using the `mysql2/promise` library

## Configuration Parameters

### Connection Pool Settings
- **Host**: Dynamically set from environment variable `DB_HOST`
- **User**: Dynamically set from environment variable `DB_USER`
- **Password**: Dynamically set from environment variable `DB_PASSWORD`
- **Database Name**: Dynamically set from environment variable `DB_NAME`
- **Port**: Dynamically set from environment variable `DB_PORT`

### Connection Pool Options
- `waitForConnections`: `true` 
  - Allows connections to wait in a queue when no connections are available
- `connectionLimit`: `10`
  - Maximum number of simultaneous database connections
- `queueLimit`: `50`
  - Maximum number of connection requests that can be queued

## Initialization and Connection Test
- An immediately invoked async function (IIFE) is used to test the database connection
- Executes a simple query `SELECT 1 + 1` to verify connectivity
- Logs successful connection or any connection errors

## Key Features
- Promise-based database connection
- Connection pooling for improved performance
- Environment-variable-based configuration
- Built-in connection testing mechanism

## Error Handling
- Catches and logs any database connection errors

## Usage
Import the database connection pool in other modules:
```javascript
import db from './path/to/database/config';

// Example query
const [rows] = await db.execute('SELECT * FROM users');
```