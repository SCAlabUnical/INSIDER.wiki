# How to use INSIDER

## Table of Contents

- [Homepage](#homepage)
  - [The Canvas](#the-canvas)
  - [The Button Menu](#the-button-menu)
  - [The JSON Representation](#the-json-representation)
- [Find Match](#find-match)
- [Set Constraints](#set-constraints)
- [Create and Modify Nodes](#create-and-modify-nodes)
- [Change Icons](#change-icons)
- [Loading Workflows)(#loading-workflows)

## Homepage

The software's homepage is composed of 3 main parts (as shown in Figure 1):

1. **The Canvas**  
   The drag-and-drop functionality enables users to manipulate and interconnect various nodes within the workflow. Additionally, several context menus are implemented, accessible via right-click, which allow users to create, modify, and delete nodes and connections based on the cursor's location.

2. **The Button Menu**  
   - *Hide JSON:* Conceals the JSON representation of the workflow (Box n.3)  
   - *Find Match:* Opens the interface for finding a match, enabling communication with the backend to determine a solution for the workflow  
   - *Set Constraints:* Allows users to define constraints and assign tags to each service  
   - *Add Node:* Facilitates the addition of a new node to the workflow  
   - *Save:* Saves the workflow in JSON format  
   - *Load:* Permits the upload of a previously created workflow

3. **The JSON Representation**  
   Displays the JSON representation of the workflow and allows users to modify it.

![Software's Homepage](https://github.com/user-attachments/assets/95793aa1-0960-463f-9575-45c9466c33c3)

*Figure 1: Software's Homepage*

---

## Find Match

This functionality enables the user (see Figure 2) to:

1. Choose a service catalog among the leading cloud providers (Amazon Web Services, Microsoft Azure, Google Cloud Platform)  
2. Select a solving method for resolving the workflow

![Find Match Functionality](https://github.com/user-attachments/assets/3014ac00-91cc-4547-9620-74776cb3a761)

*Figure 2: Find Match Functionality*

Once the catalog and the solving method have been selected, the user may click the `Run` button and await the completion of the computation. The result will be displayed on the corresponding dashboard (see Figure 3).

![The Results Dashboard](https://github.com/user-attachments/assets/3083edf2-4287-4f02-9b2d-b28dea378fd9)  

*Figure 3: The Results Dashboard*

For each abstract service in the workflow, the result dashboard displays the following details:

- The name and ID of the service  
- The type (Computation, Communication, Device, and Storage)  
- The layer where the service should be executed on (as determined by the service's constraints)  
- The associated tags  
- The proposed concrete services

---

## Set Constraints

The set constraints functionality UI (see Figure 4) allows the user to:

1. View and remove tags associated with each abstract service in the workflow  
2. Add a new tag by selecting from an extensive set of relevant options available in the dropdown menu  
3. Hover over a tag in the selection menu to display its description  
4. Configure service parameters, which will be used to determine the optimal execution layer for the service

![The Set Constraints Window](https://github.com/user-attachments/assets/9ed1f682-767d-4ed3-a9b7-274406ef0f6a)

*Figure 4: The Set Constraints Window*

---

## Create and Modify Nodes

To create a node, the user can access the dropdown menu by right-clicking on any empty area of the canvas. To modify a node, the user can open the dropdown menu by right-clicking on any existing node in the workflow. Each of these menus allows the user to specify the name of the abstract service, its type, description, and the number of nodes.

---

## Change Icons

Each node can also have an icon that will be displayed at the center of its box. This icon can be selected and changed by accessing the node's dropdown menu and selecting the `Change Icon` option. The Change Icon Window allows the user to view a preview of the icon and select the most appropriate one (see Figure 5).

![Change Icon Window](https://github.com/user-attachments/assets/1a4fc9f6-2e84-4c63-8ba5-05e0f612c6b5)

*Figure 5: Change Icon Window*

## Loading Workflows
To load a new workflow it is necessary to press the `Load` button on the button menu, then using the file system, the user is able to load a workflow (in JSON format). There are three preloaded workflows in the `INSIDER/workflows` folder:
1. Smart City
2. Industrial IoT
3. Drones
