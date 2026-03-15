# Backend API

## Platform

- Django + DRF
- JWT authentication
- PostgreSQL persistence
- Redis and Celery for asynchronous workflows

## Key Domain Areas

- accounts
- languages
- lexicon
- phrases
- sentences
- grammar_rules
- translation_engine
- datasets
- reviews
- progress
- audit

## Translation Engine

ZimLingo uses a rule-based translation engine for runtime translation.

Pipeline concept:
1. phrase match
2. normalized phrase lookup
3. token-level dictionary lookup
4. grammar rule transforms
5. output assembly
6. confidence scoring

No external AI translation APIs are part of the runtime translation path.
