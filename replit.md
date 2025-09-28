# URL Shortener Microservice

## Overview
This is a URL Shortener Microservice project originally from FreeCodeCamp, successfully imported and configured for the Replit environment. It's a full-stack Node.js application using Express.js that serves both a web interface and API endpoints for URL shortening functionality.

## Recent Changes
- 2025-09-27: Successfully imported GitHub project and configured for Replit
- Modified server configuration to bind to 0.0.0.0:5000 for Replit proxy compatibility
- Added proxy trust configuration for Replit environment
- Configured workflow and deployment settings

## Project Architecture
- **Frontend**: Static HTML/CSS served by Express.js
- **Backend**: Express.js server with CORS support
- **Port**: 5000 (configured for Replit environment)
- **Dependencies**: express, cors, body-parser, dotenv

## Structure
```
/
├── public/
│   └── style.css          # Frontend styles
├── views/
│   └── index.html         # Main HTML interface
├── index.js               # Main server file
├── package.json           # Node.js dependencies
└── sample.env             # Environment template
```

## Key Features
- Web interface for URL shortening
- API endpoint `/api/hello` for testing
- Static file serving for CSS/assets
- CORS enabled for cross-origin requests
- Configured for Replit proxy environment

## Deployment
- Configured for autoscale deployment
- Production command: `npm start`
- No build step required (static files served directly)