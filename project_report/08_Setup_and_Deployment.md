# Chapter 8: Setup and Deployment

This chapter provides instructions for setting up the project for local development and for building the application for a production environment.

## Prerequisites

Before you begin, ensure you have the following installed on your system:
-   [Node.js](https://nodejs.org/) (which includes npm)
-   [Git](https://git-scm.com/)
-   Access to a [MongoDB](https://www.mongodb.com/) database (either local or cloud-hosted)

---

## Local Development Setup

Follow these steps to run the application on your local machine for development purposes.

**1. Clone the Repository**
```bash
git clone <your-repository-url>
cd <repository-directory>
```

**2. Install Dependencies**
Install the necessary packages for both the backend and the frontend.

```bash
# Install backend dependencies
npm install

# Install frontend dependencies
npm install --prefix frontend
```

**3. Configure Environment Variables**
Create a `.env` file in the **root directory** of the project. This file will store sensitive information and configuration variables. Add the following variables to the file:

```
PORT=5000
MONGO_DB_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-jwt-secret-key>
NODE_ENV=development
```
-   `MONGO_DB_URI`: Your connection string for the MongoDB database.
-   `JWT_SECRET`: A long, random string used to sign JWTs.

**4. Run the Application**
You will need to run the backend and frontend servers in two separate terminals.

-   **Terminal 1: Start the Backend Server**
    This command starts the Node.js server with `nodemon`, which will automatically restart the server on file changes.
    ```bash
    npm run server
    ```

-   **Terminal 2: Start the Frontend Development Server**
    This command starts the Vite development server for the React application, which supports hot module replacement for a fast development experience.
    ```bash
    npm run dev --prefix frontend
    ```

**5. Access the Application**
Once both servers are running, you can access the application in your web browser at `http://localhost:3000`.

---

## Production Build and Deployment

Follow these steps to build the application for production and run it.

**1. Build the Application**
The project includes a convenient script to prepare the entire application for production.

```bash
npm run build
```
This single command performs the following actions:
1.  Installs backend dependencies (`npm install`).
2.  Installs frontend dependencies (`npm install --prefix frontend`).
3.  Creates an optimized, static build of the frontend application in the `frontend/dist` directory (`npm run build --prefix frontend`).

**2. Start the Application**
After the build process is complete, start the server in production mode.

```bash
npm start
```
This command runs `node backend/server.js`. In this configuration, the Express server is set up to serve the static frontend files from the `frontend/dist` directory, meaning you only need to run this single command for the entire application to work. The application will be available at the URL corresponding to your server's host and port (e.g., `http://localhost:5000`).