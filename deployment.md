# Deployment Guide

## Prerequisites
- Node.js 16+
- PostgreSQL 13+
- API keys for third-party services

## Environment Variables
```
DATABASE_URL=postgresql://user:pass@localhost:5432/dbname
API_KEY=your_api_key
```

## Deployment Steps
1. Build application
2. Configure environment
3. Start services

## Health Checks
- API: `/api/v1/health`
- Database connection test
