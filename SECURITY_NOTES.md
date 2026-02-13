# Security Notes

## Current state

The current workflow JSON contains direct API key headers for:

- OpenRouter
- Tavily
- Pexels

## Recommended hardening

1. Move those keys to n8n credentials (or environment variables).
2. Replace hardcoded header values with expressions (example pattern):
   - `Bearer {{$env.OPENROUTER_API_KEY}}`
3. Rotate keys after migration.
4. Restrict Google OAuth app to least privilege scopes.

## Why this matters

- Reduces accidental key leaks through exported workflow files.
- Simplifies key rotation without editing node definitions.
