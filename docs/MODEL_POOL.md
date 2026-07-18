# Model Pool Rotation

Each repository processed by the generator randomly samples a model from `MODEL_POOL` (OpenRouter / Groq endpoints):

- Distributes rate limits across multiple free-tier providers.
- Enables side-by-side comparison of structured extraction accuracy across models.
- Falls back cleanly when individual providers throttle or fail schema parsing.
