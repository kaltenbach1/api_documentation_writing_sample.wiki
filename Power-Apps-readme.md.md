# BST Connect Connector
BST Connect provides a subscription-based iPaaS product in the Microsoft Azure Cloud from BST Global. Using this API, you can connect, automate, and develop your business apps and processes. 

This connector is available in the following products and regions:
| **Service** | **Class** | **Regions**                                                                                                                                                         |
|----------------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Logic Apps | Standard | All [Logic Apps regions](https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/?products=logic-apps&regions=all) except the following: |
|                |           | -   Azure Government regions                                                                                                                                        |
|                |           | -   Azure China regions                                                                                                                                             |
|                |           | -   US Department of Defense (DoD)                                                                                                                                  |
| Power Automate | Premium | All [Power Automate regions](https://learn.microsoft.com/en-us/power-automate/regions-overview) except the following:                                               |
|                |           | -   Azure Government regions                                                                                                                                        |
|                |           | -   Azure China regions                                                                                                                                             |
|                |           | -   US Department of Defense (DoD)                                                                                                                                  |
| Power Apps | Premium | All [Power Apps regions](https://learn.microsoft.com/en-us/power-platform/admin/regions-overview#what-regions-are-available) except the following:                  |
|                |           | -   Azure Government regions                                                                                                                                        |
|                |           | -   Azure China regions                                                                                                                                             |
|                |           | -   US Department of Defense (DoD)                                                                                                                                  |

| **Connector Metadata** |                                       |
|------------------------|---------------------------------------|
| Publisher              | Microsoft                             |
| Website                | https://bstglobal.com                 |
| Privacy Policy         | https://bstglobal.com/privacy-policy/ |

# Prerequisites
You will need the following to proceed:
- A Microsoft Azure subscription
- Access to Microsoft Logic Apps and/or a Microsoft Power Apps or Power Automate plan
- An active BST11 ERP or Work Management subscription and user account


# Throttling Limits

| **Name** | **Calls** | **Renewal Period** |
|--------------------------|-----------|--------------------|
| API calls per connection | 2,400     | 60 seconds         |

# Creating a connection
The connector supports the following authentication types:

|         |                                     |             |               |
|---------|-------------------------------------|-------------|---------------|
| _Default_ | Parameters for creating connection. | All regions | Not shareable |

## Default
Applicable: All regions

Parameters for creating connection.

This is not shareable connection. If the Power App is shared with another user, the other user will be prompted to create a new connection.

| **Name** | **Type** | **Description**                                                                      | **Required** |
|----------------------|----------|--------------------------------------------------------------------------------------|--------------|
| BST Connect Hostname | string | Your BST Connect account endpoint URL. Format: https://{customer-name}.azure-api.net | True |

# Triggers
The connector supports the following triggers:

| _When a workflow event occurs_ | This trigger allows you to start a flow when a workflow action has been completed in BST11 that matches the selected options. |
|------------------------------|-----------------------------------------------------------------------------------------|

## When a workflow event occurs
Operation ID: WorkflowEventOccurs

This trigger allows you to start a flow when a workflow action has been completed in BST11 that matches the selected options.
  ### Parameters

| **Name** | **Key** | **Required** | **Type** | **Description**                                                                                                                                         |
|-------------------|----------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Environment** | environment | True | string | Dynamic list of Environments that the user can access (e.g., Production, Test).                                                                         |
| **Document Type** | documentType | True | string | Dynamic list of Documents based upon the Environment that is selected (e.g., Projects, Clients, Employees).                                             |
| **Schema** | schema | True | string | Dynamic list of Document Schemas based upon the Document Type that is selected (e.g., Draft or Final).                                                  |
| **Workflow** | workflow | True | string | Dynamic list of Workflows based upon the Document Type and Schema that is selected (e.g., Project Approval).                                            |
| **Before State** | beforeState | True | string | Dynamic list of Workflow States before the Action is taken based upon the Workflow that is selected (e.g., In, In Progress).                            |
| **Action** | workflowAction | True | string | Dynamic list of Workflow Actions based upon the selection of the Before State (e.g., Save, Submit).                                                     |
| **After State** | afterState | True | string | Dynamic list of Workflow States after the Action is taken based upon the Workflow Action that is selected (e.g., Pending Approval, Pending Processing). |
### Returns

| **Name** | **Description** | **Example** |
|---|---|---|
| **Document Id** | The system-generated unique identifier of the Document instance that triggered the workflow event. | a80ec096-ef40-08db-e70b-322f2144ec0d |
| **Document Type** | Type of document that triggered the workflow event. | Client, Project, Vendor |
| **Document Display Name** | The display name of the Document instance that triggered the workflow event. | 123456 – Client XYZ |
| **Document Timestamp** | Timestamp of the event. | 0000000002239C91 |
| **Document Metadata Created Date** | The date and time that the document instance was first created. | 2023-11-27T17:01:57Z |
| **Document Metadata Created By** | The user that created the document instance. | Jane Doe |
| **Document Metadata Last Updated Date** | The date and time that the document instance was last updated in ‘Draft’. | 2023-11-27T17:01:57Z |
| **Document Metadata Last Updated Final Date** | The date and time that the document instance was last updated in ‘Final’. | 2023-11-27T17:01:57Z |
| **Document Metadata Last Updated By** | The user that last updated the document instance, regardless of the schema (Draft or Final). | Jane Doe |
| **Document Schema** | The current schema where the document instance resides. | Final |
| **Workflow Event Id** | The system-generated unique identifier of the workflow event (for internal tracking purposes). | 4c33d4b9-fb4c-4340-8a94-0811e262d847 |
| **Workflow Id** | The system-generated unique identifier of the workflow. | 1e26c235-754d-4d5a-af51-38a219ab6e5a |
| **Workflow Name** | The name of the workflow. | MaintenanceNoApproval |
| **Workflow Caption** | The display caption of the workflow. | Maintenance No Approval |
| **Workflow Action Id** | The system-generated unique identifier of the workflow action. | ba0d04c1-0f00-415f-a2fc-020065713c60 |
| **Workflow Action Name** | The name of the workflow action. | Save, Submit, Approve |
| **Workflow Action Caption** | The display caption of the workflow action. | Save, Submit, Approve |
| **Before Action State Id** | The system-generated unique identifier of the workflow state before the workflow action was taken. | a6483165-faa1-4118-8e87-7c461e09a477 |
| **Before Action State Name** | The name of the workflow state before the workflow action was taken. | InProgress |
| **Before Action State Caption** | The display caption of the workflow state before the workflow action. | In Progress |
| **After Action State Id** | The system-generated unique identifier of the workflow state after the workflow action was taken. | a9e2da0e-55c2-4b76-8903-a050f65869d9 |
| **After Action State Name** | The name of the workflow state after the workflow action was taken. | Out |
| **After Action State Caption** | The display caption of the workflow state after the workflow action. | Out |
| **User Id** | The system-generated unique identifier of the BST11 user. | 6717fe6c-8221-08db-e707-390c96495d71 |
| **User Display Name** | The display name of the BST11 user. | Jane Doe |
# Actions
The connector supports the following actions:

|                    |                                                                                                                                                                                                                                                      |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _Create Document_ | This action creates a new parent document, like Project or Client, or child document, like Project Task or Client Address.                                                                     |
| _Add Child Document_ | This action adds a new child document to an existing parent. For example, adding new Tasks to a Project or adding new Addresses to a Client.                                                                                                      |
| _Delete Document_ | This action deletes an existing parent or child document by id.                                                                                                                     |
| _Get Document_ | This action retrieves an existing parent or child document by id. If you do not have the id of the document, you can use List Documents to look it up. |
| _Get Reference_ | This action retrieves a valid list of values for a reference lookup by searching the underlying business keys based on a “Find” value that you provide. |
| _List Documents_ | This action retrieves a list of parent or child document summary information based upon Filter criteria that you provide.                                |
| _Update Document_ | This action updates an existing parent document, like Project or Client, or child document, like Project Task or Client Address.                                                 |
## Create Document
Operation ID: CreateDocument
 
This action creates a new parent document, like Project or Client, or child document, like Project Task or Client Address.
### Parameters

| **Name** | **Key** | **Required** | **Type** | **Description**                                                                                                                                                                                                                                                               |
|---------------------|----------------|--------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Environment** | environment | True | string | Dynamic list of Environments that the user can access (e.g., Production, Test).                                                                                                                                                                                               |
| **Document Type** | documentType | True | string | Dynamic list of root or child Documents available based upon the Environment that is selected (e.g., Projects, Projects > Tasks).                                                                                                                                             |
| **Schema** | schema | True | string | Dynamic list of Document Schemas based upon the Document Type that is selected (Draft or Final).                                                                                                                                                                              |
| **Workflow** | workflow | True | string | Dynamic list of Workflows based upon the Document Type and Schema that is selected (e.g. Project Approval).                                                                                                                                                                   |
| **Workflow State** | workflowState | True | string | Dynamic list of Workflow States based upon the Workflow that is selected (e.g., In, In Progress, Pending Approval).                                                                                                                                                           |
| **Workflow Action** | workflowAction | True | string | Dynamic list of Workflow Actions based upon the Workflow State that is selected (e.g., Save, Submit, Approve).                                                                                                                                                                |
| **Parent Path** | parentPath | False | string | Required if the Document Type is a Child Document. Dynamic Data to associate the Child Document action with its correlated Parent action. To set, select the Parent Path Dynamic Data value from a prior Parent action (e.g., Get Document, Create Document, Update Document). |
### Returns
The outputs of this action will be a single instance of the selected _Document Type_ parameter.
## Add Child Document
Operation ID: AddChildDocument
This action adds a new child document to an existing parent. For example, adding new Tasks to a Project or adding new Addresses to a Client. 
### Parameters

| **Name** | **Key** | **Required** | **Type** | **Description**                                                                                          |
|-------------------------|-------------------|--------------|----------|----------------------------------------------------------------------------------------------------------|
| **Environment** | environment | True | string | Dynamic list of Environments that the user can access (e.g., Production, Test).                          |
| **Document Type** | documentType | True | string | Dynamic list of parent Documents available based upon the Environment that is selected (e.g., Projects). |
| **Child Document Type** | childDocumentType | True | string | Dynamic list of Child Documents based upon the selected Document Type (e.g., Tasks).                     |
### Returns
The outputs of this action will be a single instance of the selected _Child Document Type_.
## Delete Document
Operation ID: DeleteDocument

This action deletes an existing parent or child document by id.
### Parameters

| **Name** | **Key** | **Required** | **Type** | **Description**                                                                                                                                                                                                                                                               |
|---------------------|----------------|--------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Environment** | environment | True | string | Dynamic list of Environments that the user can access (e.g., Production, Test).                                                                                                                                                                                               |
| **Document Type** | documentType | True | string | Dynamic list of root or child Documents available based upon the Environment that is selected (e.g., Projects, Projects > Tasks).                                                                                                                                             |
| **Document Id** | documentId | True | string | The system-generated unique identifier of the Document.                                                                                                                                                                                                                       |
| **Schema** | schema | True | string | Dynamic list of Document Schemas based upon the Document Type that is selected (e.g., Draft or Final).                                                                                                                                                                              |
| **Workflow** | workflow | True | string | Dynamic list of Workflows based upon the Document Type and Schema that is selected (e.g. Project Approval).                                                                                                                                                                   |
| **Workflow State** | workflowState | True | string | Dynamic list of Workflow States based upon the Workflow that is selected (e.g., In, In Progress, Pending Approval).                                                                                                                                                           |
| **Workflow Action** | workflowAction | True | string | Dynamic list of Workflow Actions based upon the Workflow State that is selected (e.g., Save, Submit, Approve).                                                                                                                                                                |
| **Parent Path** | parentPath | False | string | Required if the Document Type is a Child Document. Dynamic Data to associate the Child Document action with its correlated Parent action. To set, select the Parent Path Dynamic Data value from a prior Parent action (e.g., Get Document, Create Document, Update Document). |
### Returns
The outputs of this action will be a summary of information from the deleted _Document Type_ parameter.
## Get Document
Operation ID: GetDocument

This action retrieves an existing parent or child document by id. If you do not have the id of the document, you can use List Documents to look it up.
### Parameters

| **Name** | **Key** | **Required** | **Type** | **Description**                                                                                                                                                                                                                                                               |
|-------------------|--------------|--------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Environment** | environment | True | string | Dynamic list of Environments that the user can access (e.g., Production, Test).                                                                                                                                                                                               |
| **Document Type** | documentType | True | string | Dynamic list of root or child Documents available based upon the Environment that is selected (e.g., Projects, Projects > Tasks).                                                                                                                                             |
| **Document Id** | documentId | True | string | The system-generated unique identifier of the Document.                                                                                                                                                                                                                       |
| **Schema** | schema | True | string | Dynamic list of Document Schemas based upon the Document Type that is selected (e.g., Draft or Final).                                                                                                                                                                              |
| **Parent Path** | parentPath | False | string | Required if the Document Type is a Child Document. Dynamic Data to associate the Child Document action with its correlated Parent action. To set, select the Parent Path Dynamic Data value from a prior Parent action (e.g., Get Document, Create Document, Update Document). |
### Returns
The outputs of this action will be a single instance of the selected _Document Type_ parameter.
## Get Reference 
Operation ID: GetDocumentReference

This action retrieves a valid list of values for a reference lookup by searching the underlying business keys based on a _Find_ value that you provide.
###Parameters

| **Name** | **Key** | **Required** | **Type** | **Description**                                                                                                                   |
|--------------------|----------------------------|--------------|----------|-----------------------------------------------------------------------------------------------------------------------------------|
| **Environment** | environment | True | string | Dynamic list of Environments that the user can access (e.g., Production, Test).                                                   |
| **Document Type** | documentType | True | string | Dynamic list of root or child Documents available based upon the Environment that is selected (e.g., Projects, Projects > Tasks). |
| **Reference Type** | documentReferenceTypeRoute | True | string | Dynamic list of References available based upon the Document Type this is selected (e.g., Client, Company, Organization, etc.).                                                                                                                                  |
| **Find** | find | True | string | A Find value used to look up a Reference and provide a valid list of values based upon a partial match (contains) of any the underlying business keys, including Code and Name.                                                                                                                                   |
| **Top** | top | True | integer | A Top value used to restrict and subset the number of results that are returned.                 |
| **Schema** | schema | True | string | Dynamic list of Document Schemas based upon the Document Type that is selected (e.g., Draft or Final).                                  |
### Returns
The outputs of this action will be a single instance of the selected _Document Type_ and _Reference Type_ parameters.
## List Documents
Operation ID: ListDocuments

This action retrieves a list of parent or child document summary information based upon _Filter_ criteria that you provide.
### Parameters

| **Name** | **Key** | **Required** | **Type** | **Description**                                                                                                                                                                                                                                                                                                                                            |
|-------------------|--------------|--------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Environment** | environment | True | string | Dynamic list of Environments that the user can access (e.g., Production, Test).                                                                                                                                                                                                                                                                            |
| **Document Type** | documentType | True | string | Dynamic list of root or child Documents available based upon the Environment that is selected (e.g., Projects, Projects > Tasks).                                                                                                                                                                                                                          |
| **Schema** | schema | True | string | Dynamic list of Document Schemas based upon the Document Type that is selected (e.g., Draft or Final).                                                                                                                                                                                                                                                           |
| **Parent Path** | parentPath | False | string | Required if the Document Type is a Child Document. Dynamic Data to associate the Child Document action with its correlated Parent action. To set, select the Parent Path Dynamic Data value from a prior Parent action (e.g., Get Document, Create Document, Update Document).                                                                              |
| **Top** | top | True | integer | A Top value used to restrict and subset the number of results that are returned.                                                                                                                                                                                                                                          |
| **Filter 1** | filter1 | False | string | Five discrete filter parameters can be used as criteria to limit the data using _Filter_ syntax. If more than one filter is specified, each parameter will be applied as an additional “AND” condition to constrain the matching results and must be specified sequentially, starting with filter1. |
| **Filter 2** | filter2 | False | string | Five discrete filter parameters can be used as criteria to limit the data using _Filter_ syntax. If more than one filter is specified, each parameter will be applied as an additional “AND” condition to constrain the matching results and must be specified sequentially, starting with filter1.                                                                                                                                                                                                                                                                                                                                                           |
| **Filter 3** | filter3 | False | string | Five discrete filter parameters can be used as criteria to limit the data using _Filter_ syntax. If more than one filter is specified, each parameter will be applied as an additional “AND” condition to constrain the matching results and must be specified sequentially, starting with filter1.                                                                                                                                                                                                                                                                                                                                                           |
| **Filter 4** | filter4 | False | string | Five discrete filter parameters can be used as criteria to limit the data using _Filter_ syntax. If more than one filter is specified, each parameter will be applied as an additional “AND” condition to constrain the matching results and must be specified sequentially, starting with filter1.                                                                                                                                                                                                                                                                                                                                                           |
| **Filter 5** | filter5 | False | string | Five discrete filter parameters can be used as criteria to limit the data using _Filter_ syntax. If more than one filter is specified, each parameter will be applied as an additional “AND” condition to constrain the matching results and must be specified sequentially, starting with filter1.                                                                                                                                                                                                                                                                                                                                                           |
### Filters 
To apply a filter, enter a filter query to a filter parameter, using the following filter query syntax:
- {property} {operator} {value}

For example, to find clients that match a name that is equal to Jim:
/api/v1/clients?filter1=name%20eq%20Jim
- {property} = name
- {operator} = eq
- {value} = Jim

#### Filter Operators

| **Operator** | **Description** | **Example** |
|--|--|--|
| eq | Equals | Name eq Jim |
| ne | Not equals | Name ne John |
| gt | Greater than | Amount gt 100.00 |
| ge | Greater than or equals | Amount ge 200.25 |
| lt | Less than | Amount lt 1000.00 |
| le | Less than or equals | Amount le 925.50 |
| co | Contains | Name co Bridge |

### Returns
The outputs of this action will be a list of documents based on the selected _Document Type_ parameter and _Filter_ criteria.

## Update Document
Operation ID: UpdateDocument

This action updates an existing parent document, like Project or Client, or child document, like Project Task or Client Address.
### Parameters

| **Name** | **Key** | **Required** | **Type** | **Description** |
|--|--|--|--|--|
| **Environment** | environment | True | string | Dynamic list of Environments that the user can access (e.g., Production, Test). |
| **Document Type** | documentType | True | string | Dynamic list of root or child Documents available based upon the Environment that is selected (e.g., Projects, Projects > Tasks). |
| **Document Id** | documentId | True | string | The system-generated unique identifier of the Document. |
| **Schema** | schema | True | string | Dynamic list of Document Schemas based upon the Document Type that is selected (e.g., Draft or Final). |
| **Workflow** | workflowName | True | string | Dynamic list of Workflows based upon the Document Type and Schema that is selected (e.g. Project Approval).  |
| **Workflow State** | stateName | True | string | Dynamic list of Workflow States based upon the Workflow that is selected (e.g., In, In Progress, Pending Approval).  |
| **Workflow Action** | workflowActionId | True | string | Dynamic list of Workflow Actions based upon the Workflow State that is selected (e.g., Save, Submit, Approve). |
| **Parent Path** | parentPath | False | string | Required if the Document Type is a Child Document. Dynamic Data to associate the Child Document action with its correlated Parent action. To set, select the Parent Path Dynamic Data value from a prior Parent action (e.g., Get Document, Create Document, Update Document). |
### Returns
The outputs of this action will be a single instance of the selected _Document Type_ parameter.

 