# Deployment and Environments

## Local Development

Run with Docker Compose:

```bash
docker compose up --build
```

## Centralized Deployment Policy

Official staging/production deployment is centralized and managed by the official ZimLingo team.

Forks and external pull requests must not deploy production environments.

## Environments

Recommended GitHub environments:
- staging
- production

Use environment protection rules and restricted deployment permissions.
