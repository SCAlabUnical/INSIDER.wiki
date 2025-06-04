# Extending INSIDER
## Table of Contents

- [Extending INSIDER](#extending-insider)
  - [Changing the OPENAI_API_KEY](#changing-the-openai_api_key)
  - [Adding new AI models](#adding-new-ai-models)
    - [Adding a new model to the frontend](#adding-a-new-model-to-the-frontend)
    - [Adding a new model to the backend](#adding-a-new-model-to-the-backend)
  - [Adding an entirely new solving methodology](#adding-an-entirely-new-solving-methodology)
  - [Adding Icons](#adding-icons)
  - [Adding Service Tags](#adding-service-tags)
  - [Adding Node Types](#adding-node-types)
  - [Adding Cloud Providers](#adding-cloud-providers)
  - [Adding Costraints](#adding-costraints)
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

It is important to note that the name of the model must be the actual name used by the OpenAI API, otherwise it won't work. You can find the references to the official OpenAI documentation. Some models like the `o1-mini` don't accept a temperature that is different from 1. If you intend to add a new model that doesn't support a temperature that is different from 1, then you need to add this model in the `ecc-workflow-api-server/app/api/solving_strategy/gptsolver/caller.py`. Other models don't accept the `developer_text`. To support this cases you need to add the new model to a list of special cases:
```
...
def call(self, developer_text: str, user_text: str):
    # Handle special cases for different models
    DEFAULT_TEMPERATURE = 1.0
    temp = self.temperature if self.model not in ["o1-mini", "your-new-model"] else DEFAULT_TEMPERATURE
    
    # Handle models that don't support developer role
    messages = [
        {
            "role": "user",
            "content": developer_text + user_text
        }
    ] if self.model in ["o1-mini", "your-new-model"] else [
        {
            "role": "developer", 
            "content": developer_text
        },
        {
            "role": "user",
            "content": user_text
        }
    ]
...
```
## Adding an entirely new solving methodology
TODO
## Adding Icons
To add new icons it is necessary to place the icon in the `/assets/imags/` folder of the frontend, then update the `flowchart.icons` array inside the `flowchart/flowchart_viewmodel.js`:
```
flowchart.icons = [
    '../assets/images/blank.svg',
    '../assets/images/brain.svg',
    '../assets/images/camera.svg',
    // ... more icons
]
```
## Adding Service Tags
To add a new tag you will need to add it to the `$scope.serviceTags` array in the `app.js`. The array is alphabetically sorted for semplicity.
```
$scope.serviceTags = [
    // ... existing tags
    "Your New Tag",
    // ... more tags
]
```
Inside the menu where the user can choose the tags, when hovering over a tag a description is displayed. To add this description to the new tag you need to update the `$scope.serviceTagsDescription`:
```
$scope.serviceTagsDescription = {
    // ... existing descriptions
    "Your New Tag": "Description of what this tag represents",
    // ... more descriptions
}
```
Is important that the name of the tag in `serviceTags` and `serviceTagsDescription` must match.
## Adding Node Types
The system currently allows for 4 types of node type: Device, Computation, Communication and Storage. To add a new node type you need to update the array `$scope.nodeTypes` in the `app.js` file:
```
$scope.nodeTypes = [
    'Device',
    'Computation', 
    'Storage',
    'Communication',
    'Your New Type' // Add here
]
```
## Adding Cloud Providers
To add a new Cloud Provider you need to upload the JSON catalog in `/catalogs` inside the frontend. This catalog must respect the JSON schema of the other catalogs. Otherwise, the backend won't recognize it. Once the new catalog is uploaded, add an object to the `$scope.defaultCatalogs` array:
```
$scope.defaultCatalogs = [
    // ... existing catalogs
    {
        provider_name: "Your Cloud Provider",
        catalog_link: "./catalogs/your_catalog.json"
    }
]
```
## Adding Costraints
Currently the application supports 3 constraints (`execution_time`, `power_consumption` and `network_bandwidth`) each of which can have one of 5 values (`very low`, `low`, `moderate`, `high` and `very high`). The constraints are fundamental to the process of choosing on which layer the service will be deployed. To add a new constraint the `$scope.categoricalConstraints` in the `app.js` needs to be updated:
```
$scope.categoricalConstraints = [
    {
        name: 'execution_time',
        options: [
            'very_low',
            'low',
            'moderate',
            'high',
            'very high'
        ]
    },
        // ... other existing constraints
    {
        name: 'your_new_constraint',
        options: [
            'option1',
            'option2',
            'option3'
        ]
    },
];
```