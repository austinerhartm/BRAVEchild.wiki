# Email Receipt and Thank You Page Documentation

## Overview
The Email Receipt and Thank You Page system extends the BRAVEChild donation platform with automated email receipts and a confirmation page that displays after successful donations. This system provides donors with immediate feedback and transaction records for their charitable contributions.

## Components

### `DonationThankYou`
A React component that displays donation confirmation details and provides navigation options after successful payment.

#### Props
```markdown
* None explicitly passed - uses React Router hooks for data access
```

#### State Structure
```javascript
{
    countdown: number // Countdown timer for auto-redirect
}
```

#### Location State Expected
```javascript
{
    donationData: {
        name: string,
        amount: number,
        transactionId: string
    }
}
```

#### Key Features
* Displays personalized thank you message
* Shows donation amount and transaction ID
* Auto-redirects to homepage after countdown
* Provides manual navigation button
* Maintains consistent site branding and navigation

#### React Hooks Used
* `useState`: For countdown timer management
* `useEffect`: For timer functionality and cleanup
* `useLocation`: To access donation data from navigation state
* `useNavigate`: For programmatic navigation

---

### `triggerReceipt`
A backend function that processes email receipt generation and delivery.

#### Parameters
```markdown
* `req`: Express Request object containing donation details
* `res`: Express Response object (not used for direct response)
```

#### Return Value
```javascript
{
    success: boolean,
    error?: string
}
```

#### Implementation Details
* Parses and validates donation amount
* Formats donation details for email template
* Calls email sending function
* Returns success/failure status
* Handles errors gracefully

---

### `generateReceiptHTML`
A utility function that creates HTML content for donation receipt emails.

#### Parameters
```markdown
* `donationDetails`: Object containing donation information
  * `donorName`: string
  * `donorEmail`: string
  * `amount`: number
  * `paymentId`: string
```

#### Return Value
```markdown
* HTML string formatted as an email receipt
```

#### Template Features
* Organization branding
* Personalized greeting
* Donation amount with proper formatting
* Transaction ID for reference
* Timestamp of donation
* Responsive design for various email clients

## API Endpoints

### `/payment/save-donation`
Endpoint that saves donation information and triggers receipt emails.

#### Request Method
```markdown
POST
```

#### Authentication
```markdown
Requires valid JWT token in Authorization header
```

#### Request Body
```javascript
{
    name: string,
    email: string,
    amount: number,
    paymentId: string
}
```

#### Response
```javascript
{
    success: boolean,
    message: string,
    donationId?: number
}
```

#### Processing Steps
1. Authenticates user request
2. Validates required fields
3. Triggers email receipt generation
4. Saves donation record to database
5. Returns success/failure response

## Database Integration

### Donations Table
The system extends the existing donations table to include additional fields:

```sql
CREATE TABLE IF NOT EXISTS donations (
    dono_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    amount DECIMAL(10,2) NOT NULL,
    payment_id VARCHAR(255),
    donator_name VARCHAR(255),
    donator_email VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id),
    INDEX idx_payment_id (payment_id)
);
```

## Email Configuration

### Nodemailer Setup
The system uses Nodemailer with SMTP relay for email delivery:

```javascript
const transporter = nodemailer.createTransport({
    host: 'smtp-relay.brevo.com',
    port: 587,
    auth: {
        user: process.env.SMTP_USER,
        pass: process.env.SMTP_PASSWORD,
    }
});
```

### Environment Variables
```markdown
* `SMTP_USER`: Email service username
* `SMTP_PASSWORD`: Email service password
* `SENDER_EMAIL`: Email address shown as sender
* `ORGANIZATION_NAME`: Organization name for branding
```

## Routing Integration

### Frontend Route
```javascript
<Route path="/thank-you" element={<DonationThankYou />} />
```

### Navigation Implementation
```javascript
navigate('/thank-you', { 
  replace: true,
  state: { 
    donationData: {
      name: `${formData.fName} ${formData.lName}`,
      amount: formData.selectedAmount || parseFloat(formData.customAmount) || 0,
      transactionId: paymentIntentId
    } 
  }
});
```

## Styling

The thank you page uses a combination of:
* Inline styles for component-specific styling
* Inherited styles from the site's global CSS
* Matching color scheme and typography with the main site

### Style Properties
```markdown
* Background colors: rgb(205, 242, 255), rgb(127, 247, 127)
* Layout: Centered content with consistent margins
* Typography: Consistent with main site headings and paragraphs
* Button styling: Matches donation form buttons
```

## Error Handling

### Email Sending Errors
* Logs detailed error information
* Returns graceful failure message
* Continues donation processing even if email fails
* Does not expose sensitive information in responses

### Missing Data Handling
* Provides default values for missing donation information
* Displays graceful fallbacks when data is incomplete
* Prevents crashes when navigation state is missing
