# Email Transporter Configuration Documentation

## Overview
This module configures a Nodemailer transporter using Brevo's SMTP relay service for sending emails.

## Configuration Details

### SMTP Server Settings
- **Host**: `smtp-relay.brevo.com`
- **Port**: `587` (Standard TLS port)
- **Authentication**: Uses environment variables for credentials

### Authentication
- **Username**: Loaded from `SMTP_USER` environment variable
- **Password**: Loaded from `SMTP_PASSWORD` environment variable

## Dependencies
- `nodemailer`: Email sending library
- `dotenv`: Environment variable management

## Transporter Creation
Creates a Nodemailer transporter using `createTransport()` method with SMTP configuration

## Usage Example
```javascript
import transporter from './path/to/mailer';

const mailOptions = {
    from: process.env.SENDER_EMAIL,
    to: 'recipient@example.com',
    subject: 'Test Email',
    text: 'This is a test email'
};

await transporter.sendMail(mailOptions);
```

## Security Considerations
- Credentials stored in environment variables
- Uses TLS for secure email transmission
- Utilizes Brevo's reliable SMTP relay service