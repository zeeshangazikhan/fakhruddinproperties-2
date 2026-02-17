# Treppan Strapi CMS - Integration Guide

This is the separate Strapi CMS repository for the Treppan campaigns project.

## Repository Structure

- **Main Frontend**: `campaigns-fakhruddin` (Next.js application)
- **CMS Backend**: `treppan-strapi-cms` (This repository - Strapi)

## Setup Instructions

### 1. Install Dependencies
```bash
pnpm install
# or
npm install
```

### 2. Development
```bash
pnpm develop
# or
npm run develop
```

Strapi will run on `http://localhost:1337`

### 3. Production Build
```bash
pnpm build
npm start
```

## Environment Variables

Create a `.env` file in the root:

```env
# Database
DATABASE_CLIENT=sqlite
DATABASE_FILENAME=./.tmp/data.db

# JWT
JWT_SECRET=your-super-secret-jwt-token

# API
API_TOKEN_SALT=your-api-token-salt
ADMIN_JWT_SECRET=your-admin-jwt-secret
```

## Connecting Frontend to Strapi

In the Next.js application (campaigns-fakhruddin), set the Strapi API URL:

### Local Development
```bash
NEXT_PUBLIC_STRAPI_URL=http://localhost:1337
```

### Production
```bash
NEXT_PUBLIC_STRAPI_URL=https://your-strapi-domain.com
```

## API Endpoints

The frontend communicates with Strapi via these main endpoints:

- **Treppan Living Prive Page**: `GET /api/treppan-living-prive-page?populate[*]=*`
- **Treppan Tower Page**: `GET /api/treppan-tower-page?populate[*]=*`
- **EOI Treppan Living Prive**: `GET /api/eoi-treppan-living-prive-page?populate[*]=*`

## Database

Currently using SQLite for development. For production, configure PostgreSQL or MySQL in `.env`

## Deployment

### Recommended Platforms
- **Railway**: https://railway.app
- **Render**: https://render.com
- **DigitalOcean**: https://www.digitalocean.com
- **Heroku**: https://www.heroku.com

### Steps
1. Push this repository to GitHub
2. Connect to your deployment platform
3. Set environment variables
4. Deploy

## Documentation

- Strapi Docs: https://docs.strapi.io
- API Reference: http://localhost:1337/documentation
