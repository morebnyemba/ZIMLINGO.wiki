# Architecture

## Vision

Digital infrastructure for Zimbabwean languages.

## High-Level Stack

Backend:
- Django
- Django REST Framework
- PostgreSQL
- Redis
- Celery

Frontend:
- Next.js web app
- React Native (Expo) mobile app

Infrastructure:
- Docker
- Docker Compose
- Nginx
- Monorepo architecture

## Monorepo Layout

- `apps/` application frontends
- `services/` backend and worker services
- `infra/` deployment infrastructure config
- `packages/` shared docs/contracts
- `datasets/` language datasets (current and planned expansion)
