# Extending INSIDER
## Changing the OPENAI_API_KEY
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

Adding new models using the OpenAI is actually very simple. Adding entirely new models using other APIs is a bit more complex.
### Adding a new model to the frontend
To add a new model to the frontend you need to add a new option inside the `ecc-workflow-designer/app.js` file, in the `$scope.solvingMethods` array:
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
This is also the method needed to add a new solving strategy entirely. Once this is done we need to manage what happens when we press run in the 'Find Match Modal' when the new model is selected. We do this by adding the following `if` to the `openFindMatchModal` function:
```
if (solvingMethod === "LLM (Your New Model)") {
    model_id = 4; // Next available ID
    console.log("Running LLM (Your New Model)...");
    response = await $scope.solveWithLLM($scope.chartViewModel.data, catalogData, model_id);
}
```
Once this is done the platform will automatically create a HTTP `POST` request to the server at the endpoint `/api/v1/solve/llm/{model_id}`. Now all we need to do is add the functionality to the backend.
### Adding a new model to the backend
The association between the `model_id` and what OpenAI model is used happens in the `ecc-workflow-api-server/app/api/solving_strategy/gptsolver/config.py` file:
```
...
model_config: dict = {
    "MODEL_CHOICES": {
        1: "gpt-3.5-turbo",
        2: "gpt-4o", 
        3: "o1-mini"
    },
    ...
}
```
Here, we just need to add a new option:
```
model_config: dict = {
    "MODEL_CHOICES": {
        1: "gpt-3.5-turbo",
        2: "gpt-4o", 
        3: "o1-mini",
        4: "gpt-4.1" # For example if we want to add the gpt-4.1 model
    },
    ...
}
```

It is important to note that the name of the model must be the actual name used by the OpenAI API, otherwise it won't work. You can find the references to the official OpenAI documentation.
## Adding an entirely new solving methodology
## Adding Icons