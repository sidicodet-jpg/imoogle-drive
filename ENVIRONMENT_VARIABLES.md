# Imoogle Drive Environment Variables Guide

This document provides a comprehensive list of all environment variables that can be used to configure Imoogle Drive.

## Core Configuration

### General Settings
- `DEV` - Environment mode (`development`, `production`)
- `LOG_LEVEL` - Logging level (`debug`, `info`, `warn`, `error`)
- `TWAKE_DRIVE_HOST` - Host for the web server (default: `localhost`)
- `STATIC_ROOT` - Root directory for static files

### Authentication & Security
- `ACCOUNTS_TYPE` - Account management type (`internal` or `remote`)
- `AUTH_JWT_SECRET` - Secret key for JWT token signing (required for production)
- `SSO_AUTHORITY` - SSO authority URL (for remote authentication)
- `SSO_CLIENT_ID` - SSO client ID
- `SSO_ISSUER` - SSO issuer URL
- `SSO_JWKS_URI` - SSO JWKS URI
- `ADMIN_ENDPOINT_SECRET` - Secret for admin endpoints

### Database Configuration
- `DB_DRIVER` - Database driver (`mongodb` or `postgres`)
- `DB_SECRET` - Database encryption secret (required)
- `DB_ENCRYPTION_ALGORITHM` - Encryption algorithm (default: `aes-256-cbc`)

#### MongoDB Settings
- `DB_MONGO_URI` - MongoDB connection URI (e.g., `mongodb://localhost:27017`)
- `DB_MONGO_DATABASE` - MongoDB database name (default: `tdrive`)

#### PostgreSQL Settings (Works with Neon, Supabase, etc.)
- `DB_POSTGRES_DBNAME` - PostgreSQL database name
- `DB_POSTGRES_HOST` - PostgreSQL host (e.g., `ep-xxx.us-east-2.aws.neon.tech` for Neon)
- `DB_POSTGRES_USERNAME` - PostgreSQL username
- `DB_POSTGRES_PASSWORD` - PostgreSQL password
- `DB_POSTGRES_PORT` - PostgreSQL port (default: `5432`)
- `DB_POSTGRES_USE_SSL` - Use SSL for PostgreSQL connection (recommended: `true` for cloud providers)

### Search Configuration
- `SEARCH_DRIVER` - Search engine driver (`mongodb`, `elasticsearch`, or `opensearch`)

#### Elasticsearch Settings
- `SEARCH_ES_ENDPOINT` - Elasticsearch endpoint URL
- `SEARCH_ES_FLUSHINTERVAL` - Flush interval for Elasticsearch
- `SEARCH_ES_USE_AUTH` - Use authentication for Elasticsearch
- `SEARCH_ES_USERNAME` - Elasticsearch username
- `SEARCH_ES_PASSWORD` - Elasticsearch password

#### OpenSearch Settings
- `SEARCH_OS_ENDPOINT` - OpenSearch endpoint URL
- `SEARCH_OS_FLUSHINTERVAL` - Flush interval for OpenSearch
- `SEARCH_OS_USE_AUTH` - Use authentication for OpenSearch
- `SEARCH_OS_USERNAME` - OpenSearch username
- `SEARCH_OS_PASSWORD` - OpenSearch password

### Storage Configuration
- `STORAGE_DRIVER` - Storage driver (`local` or `S3`)
- `STORAGE_STRATEGY` - Storage strategy (default: `local`)
- `STORAGE_SECRET` - Storage encryption secret
- `STORAGE_SECRET_BASE_IV` - Base IV for storage encryption

#### Local Storage Settings
- `STORAGE_LOCAL_PATH` - Local storage path (e.g., `/tmp/td` or `/storage/`)

#### S3 Storage Settings
- `STORAGE_S3_HOME_DIRECTORY` - S3 home directory
- `STORAGE_S3_BUCKET` - S3 bucket name
- `STORAGE_S3_REGION` - S3 region
- `STORAGE_S3_ENDPOINT` - S3 endpoint URL
- `STORAGE_S3_PORT` - S3 port
- `STORAGE_S3_USE_SSL` - Use SSL for S3 connection
- `STORAGE_S3_ACCESS_KEY` - S3 access key
- `STORAGE_S3_SECRET_KEY` - S3 secret key
- `STORAGE_S3_DISABLE_REMOVE` - Disable file removal from S3
- `STORAGE_S3_OVERRIDE_DISABLE_REMOVE_FOR_USER_ACCOUNT_DELETION` - Override disable remove for user account deletion

### Message Queue Configuration
- `PUBSUB_TYPE` - Message queue type (`local` or `amqp`)
- `PUBSUB_URLS` - AMQP URLs (array format, e.g., `["amqp://guest:guest@rabbitmq:5672"]`)

### Email Configuration
- `EMAIL_INTERFACE` - Email interface type
- `EMAIL_ENDPOINT` - Email service endpoint
- `EMAIL_API_KEY` - Email service API key
- `EMAIL_SENDER` - Default sender email address
- `EMAIL_SMTP_USER` - SMTP username
- `EMAIL_SMTP_PASSWORD` - SMTP password
- `EMAIL_SMTP_HOST` - SMTP host
- `EMAIL_SMTP_PORT` - SMTP port
- `EMAIL_SMTP_SECURE` - Use TLS for SMTP
- `EMAIL_DEBUG` - Enable email debugging
- `PLATFORM_URL` - Platform URL for email templates

### Feature Flags
- `ENABLE_FEATURE_SHARED_DRIVE` - Enable shared drive feature
- `ENABLE_FEATURE_DISPLAY_EMAIL` - Enable email display feature
- `ENABLE_FEATURE_USER_QUOTA` - Enable user quota feature
- `ENABLE_FEATURE_MANAGE_ACCESS` - Enable access management feature
- `ENABLE_FEATURE_ANTIVIRUS` - Enable antivirus scanning

### Drive Configuration
- `DRIVE_ROOT_ADMINS` - Root administrators (JSON array)
- `DRIVE_DEFAULT_LANGUAGE` - Default language
- `DRIVE_DEFAULT_COMPANY` - Default company ID
- `DRIVE_DEFAULT_USER_QUOTA` - Default user quota in bytes
- `FEATURE_AV_STATUS_ALLOWED` - Allowed antivirus statuses (JSON object)

### Antivirus Configuration
- `AV_HOST` - Antivirus service host
- `AV_PORT` - Antivirus service port
- `AV_DEBUG_MODE` - Enable antivirus debug mode
- `AV_TIMEOUT` - Antivirus scan timeout
- `AV_MAX_FILE_SIZE` - Maximum file size for antivirus scanning
- `AV_DELETE_INFECTED_FILES` - Delete infected files automatically

### Analytics & Tracking
- `SEGMENT_SECRET_KEY` - Segment analytics secret key
- `SENTRY_DSN` - Sentry error tracking DSN

### Diagnostics
- `DIAG_PROBE_SECRET` - Secret for diagnostic probes
- `DIAG_SKIP_KEYS` - Keys to skip in diagnostics (JSON array)
- `DIAG_STATS_PRINT_PERIOD_MS` - Statistics print period in milliseconds
- `DIAG_FULL_STATS_PRINT_PERIOD_MS` - Full statistics print period in milliseconds

### Migration Settings
- `COZY_DOMAIN` - Cozy domain for migration
- `COZY_OFFER` - Cozy offer type
- `COZY_MANAGER_URL` - Cozy manager URL
- `COZY_MANAGER_TOKEN` - Cozy manager token
- `MIGRATUION_POLL_INTERVAL` - Migration polling interval
- `MIGRATION_MAX_RETRIES` - Maximum migration retries

### Applications & Plugins
- `APPLICATIONS` - Applications configuration (JSON object)
- `PLUGINS_SERVER` - Plugins server URL

## Frontend Configuration

### Development Settings
- `NODE_HOST` - Backend node host URL (e.g., `http://localhost:4000` or `http://tdrive_node:4000`)
- `SSL_CERTS` - SSL certificate mode (`off`, `selfsigned`, or custom)
- `SSL_SUBJ_CN` - SSL certificate subject common name (default: `localhost`)
- `DEBUG` - Enable debug mode for certificate generation

## Quick Start Environment Variables

### Minimal Setup (Development)

#### Option 1: MongoDB (Local)
```bash
# Database
DB_DRIVER=mongodb
DB_MONGO_URI=mongodb://localhost:27017

# Search
SEARCH_DRIVER=mongodb

# Storage
STORAGE_DRIVER=local
STORAGE_LOCAL_PATH=/tmp/imoogle-drive-storage

# Message Queue
PUBSUB_TYPE=local

# Features
ENABLE_FEATURE_ANTIVIRUS=false

# Diagnostics
DIAG_PROBE_SECRET=your-secret-here
```

#### Option 2: Neon PostgreSQL (Cloud)
```bash
# Database
DB_DRIVER=postgres
DB_POSTGRES_HOST=ep-your-endpoint.us-east-2.aws.neon.tech
DB_POSTGRES_DBNAME=neondb
DB_POSTGRES_USERNAME=your-username
DB_POSTGRES_PASSWORD=your-password
DB_POSTGRES_PORT=5432
DB_POSTGRES_USE_SSL=true
DB_SECRET=your-database-encryption-secret

# Search (can use MongoDB for search even with Postgres main DB)
SEARCH_DRIVER=mongodb

# Storage
STORAGE_DRIVER=local
STORAGE_LOCAL_PATH=/tmp/imoogle-drive-storage

# Message Queue
PUBSUB_TYPE=local

# Features
ENABLE_FEATURE_ANTIVIRUS=false

# Diagnostics
DIAG_PROBE_SECRET=your-secret-here
AUTH_JWT_SECRET=your-jwt-secret
```

### Production Setup
```bash
# Environment
DEV=production
LOG_LEVEL=info

# Security
AUTH_JWT_SECRET=your-super-secret-jwt-key-here
DB_SECRET=your-database-encryption-secret

# Database (MongoDB)
DB_DRIVER=mongodb
DB_MONGO_URI=mongodb://your-mongo-host:27017
DB_MONGO_DATABASE=imoogle_drive

# Search (Elasticsearch)
SEARCH_DRIVER=elasticsearch
SEARCH_ES_ENDPOINT=http://your-elasticsearch:9200

# Storage (S3)
STORAGE_DRIVER=S3
STORAGE_S3_BUCKET=your-bucket-name
STORAGE_S3_REGION=us-east-1
STORAGE_S3_ACCESS_KEY=your-access-key
STORAGE_S3_SECRET_KEY=your-secret-key

# Message Queue
PUBSUB_TYPE=amqp
PUBSUB_URLS=["amqp://user:pass@your-rabbitmq:5672"]

# Email
EMAIL_SENDER=noreply@imoogle-drive.com
EMAIL_SMTP_HOST=your-smtp-host
EMAIL_SMTP_PORT=587
EMAIL_SMTP_USER=your-smtp-user
EMAIL_SMTP_PASSWORD=your-smtp-password

# Features
ENABLE_FEATURE_SHARED_DRIVE=true
ENABLE_FEATURE_DISPLAY_EMAIL=true
ENABLE_FEATURE_USER_QUOTA=true
ENABLE_FEATURE_MANAGE_ACCESS=true
ENABLE_FEATURE_ANTIVIRUS=false

# Diagnostics
DIAG_PROBE_SECRET=your-probe-secret
```

## Docker Compose Environment

When using Docker Compose, you can create a `.env` file in your project root with these variables, or set them directly in your `docker-compose.yml` file under the `environment` section.

## Notes

1. **Security**: Always use strong, unique secrets for production deployments
2. **Storage**: For production, S3-compatible storage is recommended over local storage
3. **Database**: MongoDB is the primary supported database, PostgreSQL support is experimental
4. **Search**: For better performance, use Elasticsearch or OpenSearch instead of MongoDB for search
5. **Message Queue**: Use AMQP (RabbitMQ) for production deployments instead of local message queue
6. **SSL**: For production, use proper SSL certificates instead of self-signed ones