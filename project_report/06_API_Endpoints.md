# Chapter 6: API Endpoints

The backend server exposes a set of RESTful API endpoints for the frontend to interact with. These endpoints handle authentication, messaging, and user data retrieval. All endpoints are prefixed with `/api`.

## Authentication Routes (`/api/auth`)

These endpoints manage user authentication.

-   **`POST /api/auth/signup`**
    -   **Description:** Registers a new user.
    -   **Request Body:** `{ "fullName", "username", "password", "confirmPassword", "gender" }`
    -   **Response:** `{ "_id", "fullName", "username", "profilePic" }`

-   **`POST /api/auth/login`**
    -   **Description:** Logs in an existing user.
    -   **Request Body:** `{ "username", "password" }`
    -   **Response:** `{ "_id", "fullName", "username", "profilePic" }` and sets a JWT cookie.

-   **`POST /api/auth/logout`**
    -   **Description:** Logs out the currently authenticated user.
    -   **Request Body:** None.
    -   **Response:** `{ "message": "Logged out successfully" }` and clears the JWT cookie.

## Message Routes (`/api/messages`)

These endpoints are for handling messages between users. They are protected and require authentication.

-   **`GET /api/messages/:id`**
    -   **Description:** Fetches the messages between the logged-in user and the user with the specified ID.
    -   **URL Parameters:** `id` - The ID of the other user in the conversation.
    -   **Response:** An array of message objects.

-   **`POST /api/messages/send/:id`**
    -   **Description:** Sends a message from the logged-in user to the user with the specified ID.
    -   **URL Parameters:** `id` - The ID of the user to send the message to.
    -   **Request Body:** `{ "message": "..." }`
    -   **Response:** The newly created message object.

## User Routes (`/api/users`)

This endpoint retrieves user information. It is protected and requires authentication.

-   **`GET /api/users`**
    -   **Description:** Fetches a list of all users in the system, excluding the currently logged-in user. This is used to populate the sidebar for starting new conversations.
    -   **Response:** An array of user objects.