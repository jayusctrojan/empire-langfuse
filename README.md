# Langfuse Deployment for Empire v7.3

Self-hosted Langfuse instance using Supabase PostgreSQL pooler connection.

## Deploy to Render

1. Fork/clone this repository
2. Connect to Render: https://dashboard.render.com/
3. Create new Web Service from this repo
4. Configure environment variables (see below)
5. Deploy

## Environment Variables

```bash
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@aws-0-us-west-1.pooler.supabase.com:6543/postgres
NEXTAUTH_URL=https://jb-langfuse.onrender.com
NEXTAUTH_SECRET=<generate with: openssl rand -base64 32>
SALT=<generate with: openssl rand -base64 32>
TELEMETRY_ENABLED=0
PORT=3000
```

## Render Configuration

- **Runtime**: Docker
- **Region**: Oregon
- **Plan**: Starter ($7/month)
- **Port**: 3000

## After Deployment

1. Access Langfuse UI at: https://jb-langfuse.onrender.com
2. Create your first project
3. Generate API keys
4. Update Empire `.env` with Langfuse credentials
