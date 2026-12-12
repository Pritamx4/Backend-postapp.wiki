# Deployment Guide

## Deployment Platform

Render

## Live Application

https://post-app-3xg1.onrender.com

## Deployment Process

1. Push the latest project changes to GitHub.
2. Configure the frontend and backend services.
3. Configure production environment variables.
4. Configure the MongoDB connection.
5. Set the correct build and start commands.
6. Deploy the application.
7. Test the deployed application.

## Environment Configuration

Configure the following according to the actual application:

- MongoDB connection string
- Backend port
- Frontend API base URL
- CORS allowed origin

## Deployment Verification

After deployment, verify:

- Application loads successfully.
- Backend APIs respond correctly.
- Database connection works.
- Create operation works.
- Read operation works.
- Update operation works.
- Delete operation works.

## Security

- Never expose database credentials.
- Never commit environment files.
- Store sensitive variables in Render environment settings.