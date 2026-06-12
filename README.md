# Real-Time Multiplayer Chess

This is a full-stack, real-time multiplayer chess application featuring user authentication, matchmaking, and a high-performance C++/WebAssembly engine for move validation.

## Features

* **Real-Time Gameplay:** Play chess against other users in real-time using Socket.io.
* **User Authentication:** Secure login and registration system using JWT (JSON Web Tokens).
* **Game Management:**
    * **Create Game:** Generate a unique game ID to share with a friend.
    * **Join Game:** Join a game using a specific ID.
    * **Find Game:** Enter a matchmaking queue to be paired with another player.
* **Persistent Game History:** View a list of your completed games, including the opponent, result, and reason (e.g., checkmate, disconnect).
* **High-Performance Logic:** Core chess move validation is written in C++ and compiled to WebAssembly (Wasm) for near-native speed and security on the server.

## Tech Stack

* **Frontend:**
    * React.js
    * React Router
    * Socket.io-client
* **Backend:**
    * Node.js
    * Express.js (for REST API)
    * Socket.io (for WebSocket communication)
    * Mongoose (for MongoDB object modeling)
    * JSON Web Token (for authentication)
* **Core Logic:**
    * C++ (for `moveValidator.cpp`)
    * WebAssembly (compiled using Emscripten)

## Project Preview

![Dashboard Preview](./assets/screenshot.png)

## How to Run Locally

### Prerequisites

* [Node.js](https://nodejs.org/)
* [MongoDB](https://www.mongodb.com/try/download/community) (running locally or a cloud instance)
* [Emscripten SDK](https://emscripten.org/docs/getting_started/downloads.html) (to compile the C++ to WebAssembly)

---

### 1. Backend Setup

1.  **Activate Emscripten Environment:**
    Open a terminal and navigate to the folder where you installed the Emscripten SDK. Run the activation script.

    ```bash
    # On Windows
    cd <path-to-your-emsdk-folder>
    .\emsdk_env.bat

    # On macOS or Linux
    cd <path-to-your-emsdk-folder>
    source ./emsdk_env.sh
    ```

2.  **Navigate to Server Directory:**
    In the **same terminal** (where Emscripten is active), navigate to the `server` directory of this project.
    ```bash
    cd <path-to-your-project>/server
    ```

3.  **Install Node.js Dependencies:**
    ```bash
    npm install
    ```

4.  **Compile C++ to WebAssembly:**
    Run the following `emcc` command. This will read the `moveValidator.cpp` file and create the `moveValidator.mjs` file that Node.js can import.
    ```bash
    emcc moveValidator.cpp -o moveValidator.mjs -s EXPORTED_FUNCTIONS="['_isValidMove','_wasm_malloc','_wasm_free']" -s EXPORTED_RUNTIME_METHODS="['cwrap','HEAPU8']" -s MODULARIZE -s ENVIRONMENT="node"
    ```
    *Note: You only need to run this command again if you make changes to `moveValidator.cpp`.*

5.  **Create Environment File:**
    Create a file named `.env` in the `server/` directory and add your configuration:
    ```.env
    MONGODB_URI=your_mongodb_connection_string
    JWT_SECRET=your_super_secret_key
    ```

6.  **Start the Server:**
    ```bash
    npm run dev
    ```
    Your server should now be running (e.g., at `http://localhost:4000`).

---

### 2. Frontend Setup

1.  **Open a new terminal** (this one does *not* need Emscripten active).
2.  Navigate to the client directory:
    ```bash
    cd <path-to-your-project>/client
    ```

3.  **Install Dependencies:**
    ```bash
    npm install
    ```

4.  **Start the Client:**
    ```bash
    npm run dev
    ```
    Your React app should now be running (e.g., at `http://localhost:5173`).

### 3. Play!

Open the client URL (`http://localhost:5173`) in your browser. You can register a new account, log in, and start a game