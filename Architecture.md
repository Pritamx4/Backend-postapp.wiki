# Project Architecture

The application follows a client-server architecture.

## Architecture Diagram

    User
      |
      v
    React Frontend
      |
      | HTTP Requests
      v
    Express.js Server
      |
      v
    Node.js Backend
      |
      | Database Operations
      v
    MongoDB Database

## Frontend

The frontend is responsible for:

- Displaying application interfaces.
- Handling user interactions.
- Sending API requests.
- Displaying server responses.

## Backend

The backend is responsible for:

- Handling incoming HTTP requests.
- Processing application logic.
- Managing CRUD operations.
- Communicating with MongoDB.
- Sending API responses.

## Database

MongoDB stores the application data and allows the backend to retrieve, update, and delete records.

## Communication

The frontend communicates with the backend using REST APIs over HTTP.