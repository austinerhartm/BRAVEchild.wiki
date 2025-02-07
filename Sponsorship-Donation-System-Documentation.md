# Sponsorship Donation System Documentation #
This documentation provides an overview of the sponsorship donation system, which consists of three main components: sponsor.js, submit_sponsor.js, and DonationForm.js. These components work together to handle donation submissions from users and store them in a database.


# Overview #
The sponsorship donation system allows users to submit donations through a form. The data is sent to a backend API, which stores the donation information in a database. The system consists of:

A backend API endpoint (sponsor.js) to handle donation requests.

A service function (submit_sponsor.js) to send donation data to the backend.

A React component (DonationForm.js) to render the donation form and handle user input.

API Endpoint (sponsor.js)
Description
This file defines an Express.js router that handles POST requests to the /donate endpoint. It receives donation data, validates it, and stores it in the database.

Endpoint
POST /donate: Accepts donation data and stores it in the sponsors table.

Request Body
The following fields are required:

user_id (number): The ID of the user making the donation.

amount (number): The donation amount.

for_child (string): Specifies the recipient of the donation (e.g., "all").


## Service Function (submit_sponsor.js) ##
Description
This file contains a function submit_sponsor that sends donation data to the backend API. It constructs the request payload and handles the API response.

Parameters
sponsorData (object): Contains the donation data (e.g., amount).

Request Payload
The function sends the following data to the /donate endpoint:

Response
Success: Returns the JSON response from the API.

Error: Throws an error if the request fails.

## React Component (DonationForm.js) ##
Description
This React component renders a donation form and handles user input. When the form is submitted, it calls the submit_sponsor function to send the data to the backend.

State Variables
fname: Stores the user's first name.

lname: Stores the user's last name.

email: Stores the user's email address.

amount: Stores the donation amount.

message: Stores a success or error message to display to the user.

Form Fields
First Name

Last Name

Email

Amount ($)

Event Handlers
handleSubmit: Handles form submission, calls submit_sponsor, and updates the state with the result.

Flow of Data
The user fills out the donation form in the DonationForm component.

On submission, the submit_sponsor function is called with the form data.

The submit_sponsor function sends a POST request to the /donate endpoint.

The sponsor.js API endpoint validates the data and inserts it into the database.

The API responds with a success or error message, which is displayed to the user.

Error Handling
Form Validation: The form ensures all required fields are filled out.

API Errors: Errors from the API are caught and displayed to the user.

Database Errors: Database errors are logged and returned to the client.

Dependencies
Backend: Express.js, MySQL (or another database driver).

Frontend: React, Fetch API.