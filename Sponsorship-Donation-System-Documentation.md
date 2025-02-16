# Sponsor Donation System

## Overview
The Sponsor Donation system is a React-based donation platform that allows users to make either monthly or one-time donations. The system consists of multiple components that handle different aspects of the donation process, from selecting amounts to collecting donor information.

## Components

### `SponsorDonation`
The main container component that manages the overall donation form state and logic.

#### Props
```markdown
* `onSubmit` (optional): Function to override default submit behavior when used in other contexts (e.g., homepage)
```

#### State Structure
```javascript
{
    isMonthly: boolean,
    selectedAmount: number | null,
    customAmount: string,
    fName: string,
    lName: string,
    email: string
}
```

#### Key Features
* Form validation
* Amount validation
* Error handling
* State management for all child components
* Routing capability for form submission

---

### `ContributionToggle`
A toggle component that allows users to switch between monthly and one-time donations.

#### Props
```markdown
* `isMonthly`: boolean - Current state of the toggle
* `onChange`: (value: boolean) => void - Handler for toggle changes
```

#### CSS Classes
```markdown
* `.toggle-container`: Main container
* `.toggle-option`: Individual toggle buttons
* `.active`: Applied to the currently selected option
```

---

### `PresetAmountButtons`
Displays a row of preset donation amount buttons.

#### Props
```markdown
* `amounts`: number[] - Array of preset donation amounts
* `selectedAmount`: number | null - Currently selected amount
* `onSelect`: (amount: number) => void - Handler for amount selection
```

#### CSS Classes
```markdown
* `.preset-amounts`: Container for amount buttons
* `.amount-button`: Individual amount buttons
* `.selected`: Applied to the currently selected amount
```

---

### `CustomAmountField`
Allows users to enter a custom donation amount.

#### Props
```markdown
* `value`: string - Current custom amount value
* `onChange`: (value: string) => void - Handler for amount changes
* `onFocus`: () => void - Handler for field focus event
* `onBlur`: () => void - Handler for field blur event
```

#### Features
* Minimum amount validation
* Clear selected preset amount on focus
* Validate amount on blur

---

### `DonationForm`
Collects donor information through a form interface.

#### Props
```markdown
* `formData`: Object containing form field values
* `onChange`: (event: ChangeEvent) => void - Handler for form field changes
* `errors`: Object containing form validation errors
```

#### Form Fields
* First Name
* Last Name
* Email

## Validation Rules

### Amount Validation
* Minimum donation amount: $5
* Either preset amount or valid custom amount required
* Custom amount validated on blur
* Allows typing below minimum while focused

### Form Validation
* All fields (fName, lName, email) are required
* Valid donation amount required
* Validation performed on form submission

## State Management

The system uses React's useState hook for state management with the following key states:
* Form data (donor information)
* Error messages
* Input validation states
* Toggle states

## Error Handling

The system provides error feedback for:
* Missing required fields
* Invalid donation amounts
* Form submission errors

## Usage Example

```javascript
// Basic usage in a React component
import SponsorDonation from './components/SponsorDonation';

const HomePage = () => {
    const handleDonationSubmit = (e, formData) => {
        // Handle donation submission
        navigate('/sponsor-donation', { state: formData });
    };

    return (
        <SponsorDonation onSubmit={handleDonationSubmit} />
    );
};
```

## Styling

The system uses separate CSS files for each component to maintain clean separation of concerns:
* `SponsorDonations.css`
* `ContributionToggle.css`
* `PresetAmountButtons.css`
* `CustomAmountField.css`
* `DonationForm.css`

Each component's styles are scoped to prevent conflicts and maintain modularity.

## Navigation

The system supports navigation between pages while maintaining form state:
* Form data can be passed between pages using React Router's location state
* Form fields are preserved when navigating from home page to sponsor page
* Validation only occurs on the sponsor donation page

## Component Directory Structure
```
src/
├── components/
│   ├── SponsorDonation.js
│   ├── sponsor/
│   │   ├── ContributionToggle.js
│   │   ├── PresetAmountButtons.js
│   │   ├── CustomAmountField.js
│   │   └── DonationForm.js
│   └── styles/
│       ├── SponsorDonations.css
│       ├── ContributionToggle.css
│       ├── PresetAmountButtons.css
│       ├── CustomAmountField.css
│       └── DonationForm.css
```