# Installation and Setup

Follow these steps to run the project locally.

## Prerequisites

Make sure you have installed:

- Node.js
- npm
- Git
- MongoDB

## Step 1: Clone Repository

    git clone https://github.com/Pritamx4/Backend-postapp.git

## Step 2: Navigate to Project

    cd Backend-postapp

## Step 3: Backend Setup

    cd Backend
    npm install

Create the required environment configuration file.

Example:

    MONGODB_URI=your_mongodb_connection_string
    PORT=your_backend_port

Check the backend source code for the exact environment variable names.

## Step 4: Start Backend

Use the development script defined in Backend/package.json.

For example:

    npm run dev

## Step 5: Frontend Setup

Open another terminal.

    cd Frontend
    npm install

Configure the frontend API URL according to the project's environment configuration.

## Step 6: Start Frontend

Use the script defined in Frontend/package.json.

For example:

    npm run dev

## Step 7: Open Application

Open the local URL displayed in your terminal.

Usually:

    http://localhost:5173

The actual port depends on the frontend configuration.