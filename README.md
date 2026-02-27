# Node.js Language Metrics Test

A minimal Node.js app for testing Heroku's language runtime metrics feature.

## Features

- Simple Express server with health check endpoint
- Displays Node.js version and memory usage
- Configured for Heroku deployment

## Local Development

```bash
npm install
npm start
```

Visit http://localhost:3000 to see the app running.

## Heroku Deployment

```bash
# Create Heroku app
heroku create

# Deploy
git push heroku main

# Enable language runtime metrics (if needed)
heroku labs:enable "runtime-heroku-metrics" -a <your-app-name>

# View metrics
heroku open
heroku metrics
```

## Endpoints

- `/` - Main endpoint showing app info and metrics
- `/health` - Health check endpoint
