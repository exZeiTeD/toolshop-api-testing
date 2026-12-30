# Toolshop API Testing

[English](README.md) | [Русский](README_RU.md)

## About the Project

This is a manual API testing portfolio project based on the [Practice Software Testing](https://practicesoftwaretesting.com/) application.

The main goal of this project is to practice REST API testing, analyze API responses, check application behavior, and document test results.

## Application and API

- **Application:** https://practicesoftwaretesting.com/
- **API Base URL:** https://api.practicesoftwaretesting.com
- **API Documentation:** https://api.practicesoftwaretesting.com/api/documentation

## Tools

- **Postman** — sending API requests and checking responses.
- **Google Sheets** — writing test cases and recording test results.
- **Git and GitHub** — version control and project documentation.

## Postman Setup

### Import the Collection

1. Download `postman/toolshop-api-testing-public.collection.json` from this repository.
2. Open Postman.
3. Click **Import** and select the downloaded JSON file.

### Configure the Environment

Create a new environment named `Toolshop - Local` and add the following variables:

| Variable | Value |
|---|---|
| `baseUrl` | `https://api.practicesoftwaretesting.com` |
| `email` | Your test account email |
| `password` | Your test account password |
| `userId` | Your test user ID |
| `cartId` | Your test cart ID |

Select this environment before sending requests.

### Authentication

1. Run `POST - Succesful Login` using your test account credentials.
2. Copy the `access_token` value from the response.
3. Set the corresponding `json_web_token_*` collection variable used by the authenticated request.
4. Send the request.

The collection uses separate token variables for authenticated requests. Tokens are not automatically saved after login.

### Test Data

Some requests contain predefined product and cart IDs. These IDs refer to the original practice data and may need to be replaced with valid IDs from your own test session.

**Note:** Use your own test account and test data. Be careful when executing DELETE requests: they remove products from a cart or delete the cart itself. Never publish passwords or access tokens.

## Testing Scope

The project covers the following API modules:

- **Products** — retrieving, searching, filtering, creating, and updating products (PUT and PATCH).
- **Users & Authentication** — login, authentication tokens, user profile, logout, and profile updates.
- **Carts** — creating carts, adding and removing products, retrieving cart data, and updating product quantity.

## Testing Activities

The following testing activities were performed:

- Positive and negative testing.
- Checking HTTP methods and status codes.
- Validating request parameters and JSON bodies.
- Checking response data and data types.
- Working with Bearer Token authentication.
- Comparing actual API behavior with OpenAPI documentation.
- Verifying data changes with follow-up GET requests.
- Recording test results and observations.

## Project Structure

The repository contains project documentation, Postman collections, and test cases.

## Notes

This is a learning and portfolio project. Testing was performed manually using Postman. The project does not claim complete API coverage.

Some observations require additional investigation or clarification against business requirements.

## Project Status

Practical API testing has been completed for the selected scenarios. Project documentation and materials are being prepared for publication.