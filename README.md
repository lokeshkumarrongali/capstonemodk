# Capstone — Node.js Backend Scaffold

A small backend starter for experimenting with HTTP services and environment configuration.

## Features

- Express root endpoint returns a basic response
- Separate application and HTTP server modules
- CORS and environment configuration

## Technology

Node.js, Express, CORS, dotenv.

## Getting started

```sh
git clone https://github.com/lokeshkumarrongali/capstonemodk.git
cd capstonemodk
cd Backend
npm ci
node server.js
```

Open `http://localhost:3000/`. An optional local `PORT` environment variable sets the port. The current test script is a placeholder.

## Project structure

- `Backend/app.js` — Express application
- `Backend/server.js` — HTTP entry point
- `Backend/package.json` — dependency manifest

## Notes

This is an early scaffold, not a complete capstone product. Keep environment secrets local and remove any credential-bearing files from tracking.
