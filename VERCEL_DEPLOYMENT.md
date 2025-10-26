# Deploying Imoogle Drive to Vercel

This guide explains how to deploy Imoogle Drive to Vercel. Since Imoogle Drive is a full-stack application, you'll need to deploy the frontend to Vercel and host the backend separately.

## Architecture Overview

- **Frontend**: React app (can be deployed to Vercel)
- **Backend**: Node.js API server (needs separate hosting like Railway, Render, or DigitalOcean)
- **Database**: Neon PostgreSQL (or MongoDB Atlas)
- **Storage**: S3-compatible storage (AWS S3, Cloudflare R2, etc.)

## Option 1: Frontend on Vercel + Backend Elsewhere (Recommended)

### Step 1: Deploy Backend First

Deploy your backend to a service like:
- **Railway** (recommended for Node.js)
- **Render**
- **DigitalOcean App Platform**
- **Heroku**
- **AWS ECS/Fargate**

### Step 2: Vercel Environment Variables

Add these environment variables in your Vercel project settings:

#### Core Frontend Configuration
```bash
# Build Configuration
NODE_ENV=production
CI=false

# API Configuration (CRITICAL - Point to your backend)
REACT_APP_API_ROOT_URL=https://your-backend-domain.com
REACT_APP_WEBSOCKET_URL=wss://your-backend-domain.com
REACT_APP_FRONT_ROOT_URL=https://your-vercel-app.vercel.app

# Development Settings (for Vercel builds)
REACT_APP_ENV_DEV=false
REACT_APP_ENV_DEV_AUTH=internal

# Optional: Analytics & Monitoring
REACT_APP_SENTRY_DSN=your-sentry-dsn-here
```

#### Backend Environment Variables (for your backend hosting service)
```bash
# Database (Neon PostgreSQL)
DB_DRIVER=postgres
DB_POSTGRES_HOST=ep-your-endpoint.us-east-2.aws.neon.tech
DB_POSTGRES_DBNAME=neondb
DB_POSTGRES_USERNAME=your-username
DB_POSTGRES_PASSWORD=your-password
DB_POSTGRES_PORT=5432
DB_POSTGRES_USE_SSL=true
DB_SECRET=your-database-encryption-secret

# Security
AUTH_JWT_SECRET=your-super-secret-jwt-key
ADMIN_ENDPOINT_SECRET=your-admin-secret

# Storage (S3 or compatible)
STORAGE_DRIVER=S3
STORAGE_S3_BUCKET=your-bucket-name
STORAGE_S3_REGION=us-east-1
STORAGE_S3_ACCESS_KEY=your-access-key
STORAGE_S3_SECRET_KEY=your-secret-key
STORAGE_S3_ENDPOINT=s3.amazonaws.com
STORAGE_S3_USE_SSL=true

# Search
SEARCH_DRIVER=mongodb
# OR for better performance:
# SEARCH_DRIVER=elasticsearch
# SEARCH_ES_ENDPOINT=your-elasticsearch-url

# Message Queue
PUBSUB_TYPE=local
# OR for production:
# PUBSUB_TYPE=amqp
# PUBSUB_URLS=["amqp://user:pass@your-rabbitmq:5672"]

# Email
EMAIL_SENDER=noreply@imoogle-drive.com
EMAIL_SMTP_HOST=smtp.gmail.com
EMAIL_SMTP_PORT=587
EMAIL_SMTP_USER=your-email@gmail.com
EMAIL_SMTP_PASSWORD=your-app-password

# Features
ENABLE_FEATURE_SHARED_DRIVE=true
ENABLE_FEATURE_DISPLAY_EMAIL=true
ENABLE_FEATURE_USER_QUOTA=true
ENABLE_FEATURE_MANAGE_ACCESS=true
ENABLE_FEATURE_ANTIVIRUS=false

# Platform URLs
PLATFORM_URL=https://your-vercel-app.vercel.app

# Diagnostics
DIAG_PROBE_SECRET=your-probe-secret
LOG_LEVEL=info
```

### Step 3: Vercel Configuration Files

Create these files in your project root:

#### `vercel.json`
```json
{
  "version": 2,
  "builds": [
    {
      "src": "tdrive/frontend/package.json",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "build"
      }
    }
  ],
  "routes": [
    {
      "src": "/static/(.*)",
      "dest": "/static/$1"
    },
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ],
  "buildCommand": "cd tdrive/frontend && npm run build",
  "outputDirectory": "tdrive/frontend/build",
  "installCommand": "cd tdrive/frontend && npm install"
}
```

#### `.vercelignore`
```
tdrive/backend/
tdrive/connectors/
Documentation/
docker-compose*.yml
Dockerfile*
*.md
!README.md
.git/
node_modules/
```

### Step 4: Frontend Environment Configuration

Create `tdrive/frontend/src/app/environment/environment.ts`:
```typescript
export default {
  env_dev: false,
  sentry_dsn: process.env.REACT_APP_SENTRY_DSN || false,
  front_root_url: process.env.REACT_APP_FRONT_ROOT_URL || window.location.origin,
  api_root_url: process.env.REACT_APP_API_ROOT_URL || window.location.origin,
  websocket_url: process.env.REACT_APP_WEBSOCKET_URL || window.location.origin.replace('http', 'ws')
};
```

## Option 2: Serverless Functions (Advanced)

If you want to try running the backend as Vercel serverless functions (experimental):

### Additional Vercel Environment Variables
```bash
# All the backend environment variables from above, plus:
VERCEL_ENV=production
SERVERLESS=true
```

### Create `api/` directory structure
You would need to refactor the backend to work with Vercel's serverless function structure, which is complex and not recommended for this application.

## Deployment Steps

### 1. Prepare Your Repository
```bash
# Make sure you have the environment.ts file
cp tdrive/frontend/src/app/environment/environment.ts.dist tdrive/frontend/src/app/environment/environment.ts

# Edit the environment.ts file to use environment variables
```

### 2. Deploy Backend
Deploy your backend to Railway, Render, or similar service with all the backend environment variables.

### 3. Deploy to Vercel
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

Or connect your GitHub repository to Vercel dashboard and deploy automatically.

### 4. Configure Domain & CORS
Make sure your backend allows CORS requests from your Vercel domain:
```javascript
// In your backend CORS configuration
const allowedOrigins = [
  'https://your-vercel-app.vercel.app',
  'https://your-custom-domain.com'
];
```

## Required Services for Full Deployment

1. **Vercel**: Frontend hosting
2. **Railway/Render**: Backend API hosting
3. **Neon**: PostgreSQL database
4. **AWS S3/Cloudflare R2**: File storage
5. **Optional**: Elasticsearch for better search
6. **Optional**: RabbitMQ for message queue
7. **Optional**: SMTP service for emails

## Environment Variables Summary for Vercel

### Minimum Required for Vercel (Frontend)
```bash
NODE_ENV=production
REACT_APP_API_ROOT_URL=https://your-backend-domain.com
REACT_APP_WEBSOCKET_URL=wss://your-backend-domain.com
REACT_APP_FRONT_ROOT_URL=https://your-vercel-app.vercel.app
```

### Backend Hosting Service (Railway/Render)
Use all the environment variables from the main ENVIRONMENT_VARIABLES.md file.

## Troubleshooting

### Common Issues:
1. **CORS Errors**: Make sure backend allows requests from Vercel domain
2. **Build Failures**: Check that all dependencies are in package.json
3. **API Connection**: Verify REACT_APP_API_ROOT_URL points to correct backend
4. **WebSocket Issues**: Ensure WebSocket URL uses wss:// for HTTPS sites

### Build Command Issues:
If build fails, try these build commands in Vercel:
```bash
cd tdrive/frontend && npm install && npm run build
```

## Cost Estimation

- **Vercel**: Free tier available, Pro starts at $20/month
- **Railway**: $5/month for backend hosting
- **Neon**: Free tier available, Pro starts at $19/month
- **AWS S3**: Pay per usage, typically $1-5/month for small apps
- **Total**: ~$25-50/month for a production setup

## Alternative: All-in-One Solutions

Consider these alternatives for simpler deployment:
- **Railway**: Can host both frontend and backend
- **Render**: Full-stack hosting
- **DigitalOcean App Platform**: Complete solution
- **AWS Amplify**: Full-stack with AWS integration