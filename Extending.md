# Extending INSIDER
## Change the OPENAI_API_KEY
Inside the `INSIDER/ecc-workflow-api-server/Dockerfile.dev` file substitute this:
```bash
ENV GPT_KEY <OpenAI_API_KEY>
```
with your own OPENAI API key.
## Adding new OpenAI models
## Adding Icons