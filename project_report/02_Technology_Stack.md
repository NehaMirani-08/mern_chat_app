# Chapter 2: Technology Stack

This project leverages a modern and powerful set of technologies to deliver a full-featured real-time chat application. The stack is divided into two main components: the backend server and the frontend client.

## Backend Technologies

The server-side is built with Node.js and Express.js, providing a robust foundation for the application's logic and API.

-   **Node.js:** A JavaScript runtime environment that executes JavaScript code outside a web browser.
-   **Express.js:** A minimal and flexible Node.js web application framework that provides a rich set of features for web and mobile applications.
-   **MongoDB:** A NoSQL, document-oriented database used to store application data, such as user profiles and messages.
-   **Mongoose:** An Object Data Modeling (ODM) library for MongoDB and Node.js, which manages relationships between data and provides schema validation.
-   **Socket.io:** A library that enables real-time, bidirectional, and event-based communication between the web client and server.
-   **JSON Web Token (JWT):** Used for creating access tokens for authentication and authorization.
-   **Bcrypt.js:** A library for hashing user passwords before storing them in the database.
-   **cookie-parser:** Middleware to parse `Cookie` header and populate `req.cookies` with an object keyed by the cookie names.
-   **dotenv:** A zero-dependency module that loads environment variables from a `.env` file into `process.env`.

## Frontend Technologies

The client-side is a modern single-page application (SPA) built with React.

-   **React:** A JavaScript library for building user interfaces.
-   **Vite:** A fast frontend build tool that significantly improves the development experience.
-   **React Router DOM:** A library for handling client-side routing in the React application.
-   **Socket.io Client:** The client-side library for Socket.io to establish real-time communication with the server.
-   **Zustand:** A small, fast, and scalable state management solution for React.
-   **TailwindCSS:** A utility-first CSS framework for rapidly building custom user interfaces.
-   **Daisy UI:** A component library for TailwindCSS that provides pre-styled components like buttons, cards, and modals.
-   **React Hot Toast:** A library for adding beautiful, lightweight, and customizable notifications to the app.
-   **React Icons:** A library that provides a vast collection of popular icons to use in the project.