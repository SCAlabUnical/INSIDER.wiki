# Extending INSIDER
## Change the OPENAI_API_KEY
Inside the `INSIDER/ecc-workflow-api-server/Dockerfile.dev` file substitute this:
```bash
ENV GPT_KEY <OpenAI_API_KEY>
```
with your own OPENAI API key.
## Adding new AI models
The application currently supports 3 AI Models:
- GPT 3.5-turbo (model_id: 1)
- GPT 4o (model_id: 2)
- o1-mini (model_id: 3)
Adding new OpenAI models is actually very simple. Adding entirely new models using other APIs is a bit more complex.
### Adding a new model to the frontend
To add a new model to the frontend you need to add a new option inside the `app.js` file, in the `$scope.solvingMethods` array:
```
$scope.solvingMethods = [
    "LLM (GPT 3.5-turbo)",
    "LLM (GPT 4o)", 
    "LLM (o1-mini)",
    "LLM (Your New Model)", // Add here
    "Linear Programming",
    "Petri Net"
]
```
This is also the method needed to add a new solving strategy entirely.

### Adding a new model to the backend
## Adding an entirely new solving methodology
## Adding Icons