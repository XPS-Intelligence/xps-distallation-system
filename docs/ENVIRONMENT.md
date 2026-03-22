# xps-distallation-system Environment

## Platform assumptions
- GitHub = source of truth
- Railway = runtime for distillation jobs when cloud execution is needed
- Docker = local validation
- Postgres = structured state
- Redis = queueing and scheduled jobs

## Variables
- DATABASE_URL=
- REDIS_URL=
- GROQ_API_KEY=
- OLLAMA_CLOUD_API_KEY=
- OPENAI_API_KEY=
