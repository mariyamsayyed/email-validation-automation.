# email-validation-automation.
An automated email validation workflow built using Make.com, HTTP requests and webhooks.
# Email Validation Automation

## About the Project

This is one of my beginner automation projects, built using Make.com.

The main objective is to automate the email validation process. The workflow uses HTTP requests and webhooks to transfer email-related data between two separate Make.com scenarios.

I built this project to understand how automation works and how different services communicate with each other.

## Tools & Technologies Used

- **Make.com:** To create and manage automation workflows.
- **HTTP Requests:** To send data to an external endpoint.
- **Webhooks:** To receive and transfer data between scenarios.
- **JSON:** To structure and exchange data.

## How Does It Work?

The automation consists of two scenarios.

### Scenario 1 – Sending Data

1. The Set Variable module stores the email address.
2. The HTTP module sends an HTTP POST request.
3. The email-related data is sent to the receiving webhook.

### Scenario 2 – Receiving Data

1. A Custom Webhook receives the incoming data.
2. The received information is processed.
3. The workflow is intended to identify whether an email address is valid or invalid.

## Challenges Faced

While building this project, I faced a few challenges:

- Understanding how two separate Make.com scenarios communicate.
- Configuring HTTP POST requests.
- Understanding webhook responses.
- Troubleshooting JSON parsing errors.
- Understanding the difference between `is_gmail` and `is_valid`.

## What I Learned

- How to create automation workflows using Make.com.
- How HTTP requests work.
- How webhooks transfer data between scenarios.
- How JSON structures and data mapping work.
- How to troubleshoot errors during automation development.

## Current Status

In Progress – Working on integrating actual email validation functionality and processing the validation results.

## Future Improvements

- Integrate an email verification API.
- Add conditional routing for valid and invalid email addresses.
- Improve error handling.

---

*Built as part of my learning journey in automation and workflow development.*
