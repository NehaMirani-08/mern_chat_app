# Chapter 4: Frontend Architecture

The frontend of the application is a modern Single Page Application (SPA) built with React and Vite. It follows a component-based architecture that promotes reusability and separation of concerns. The main entry point for the client-side application is `frontend/src/main.jsx`.

The `frontend/src/` directory is organized as follows:

### `assets/`

This directory stores static assets such as images, logos, or fonts that are used within the application.

### `components/`

This is a core directory containing reusable UI components that are used across different parts of the application. These components are designed to be modular and independent. Examples include:
-   `sidebar/`: Components related to the chat sidebar, like `Conversation.jsx` and `LogoutButton.jsx`.
-   `messages/`: Components for the message area, such as `Message.jsx`, `MessageInput.jsx`, and `MessageContainer.jsx`.
-   `skeletons/`: Loading skeletons used to improve the user experience while data is being fetched.

### `context/`

This directory holds React Context providers. For instance, `AuthContext.jsx` is used to provide authentication status and user information to the entire component tree, allowing any component to access this global state.

### `hooks/`

This directory contains custom React hooks that encapsulate and reuse stateful logic. Examples include:
-   `useLogin.js`: A hook to handle the login logic.
-   `useListenMessages.js`: A hook to listen for incoming messages using Socket.io.
-   `useSendMessage.js`: A hook to handle the logic for sending messages.

### `pages/`

This directory contains the top-level components for each page or view in the application. These components are typically assembled from the smaller, reusable components found in the `components/` directory. The main pages are:
-   `home/HomePage.jsx`: The main chat interface.
-   `login/LoginPage.jsx`: The user login page.
-   `signup/SignUpPage.jsx`: The user registration page.

### `zustand/`

This directory contains the state management logic using Zustand. It defines a global store, for example `useConversation.js`, which manages the state related to conversations, such as the currently selected conversation and the list of messages.

### `App.jsx`

This is the root component of the React application. It sets up the main application layout and routing using `react-router-dom`, directing users to the appropriate pages based on the URL and their authentication status.

### `main.jsx`

This is the entry point of the frontend application. It renders the root `App` component into the DOM and wraps it with necessary providers, such as the `AuthContext.Provider` and `BrowserRouter`.