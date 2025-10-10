# Chapter 3: Backend Architecture

The backend of this application is built with Node.js and follows a modular and organized structure to separate concerns, making the codebase easier to maintain and scale. The main entry point for the server is `server.js`.

The backend is organized into the following directories:

### `controllers/`

This directory contains the business logic of the application. Each file corresponds to a specific resource (e.g., `auth.controller.js`, `message.controller.js`) and exports functions that are responsible for handling incoming requests, interacting with the database via models, and sending back responses.

### `db/`

This directory holds the database connection logic. It typically contains a single file (e.g., `connectToMongoDB.js`) that exports a function to establish a connection with the MongoDB database using Mongoose.

### `middleware/`

This directory contains custom middleware functions used in the Express application. A key piece of middleware here is for protecting routes. For example, `protectRoute.js` verifies the JWT token from incoming requests to ensure that only authenticated users can access certain endpoints.

### `models/`

This directory defines the data structure of the application. It contains Mongoose schemas that model the application's data. For instance, you will find `user.model.js` and `message.model.js`, which define the structure for user and message documents in the MongoDB database.

### `routes/`

This directory contains the API route definitions. Each file maps specific HTTP endpoints (e.g., `/api/auth/login`, `/api/messages/send/:id`) to the corresponding controller functions. This separation keeps the routing logic clean and organized.

### `socket/`

This directory is dedicated to the real-time functionality of the application. It contains the main Socket.io setup file (`socket.js`), which handles connection events, manages user online status, and listens for and emits real-time events like new messages.

### `utils/`

This directory holds utility functions that can be reused across the application. A common example is a function for generating JWT tokens (`generateToken.js`), which is used during the authentication process.

### `server.js`

This is the main entry point of the backend application. It is responsible for:
-   Initializing the Express app.
-   Connecting to the MongoDB database.
-   Setting up middleware (including cookie-parser and JSON parsing).
-   Mounting the API routes.
-   Initializing the Socket.io server.
-   Starting the server to listen for incoming requests on a specified port.