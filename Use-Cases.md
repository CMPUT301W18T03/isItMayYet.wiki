## Table of Contents
0000. [SampleFormat](Use-Cases#sampleformat)
1. [AddRequestedTask](Use-Cases#addrequestedtask)
2. [ViewRequestedTasks](Use-Cases#viewrequestedtasks)
3. [EditRequestedTask](Use-Cases#editrequestedtask)



***


#### AddRequestedTask
| **Use Case 1** | AddRequestedTask |
|:--- | :--- |
| **Related User Story** | US 01.01.01, US 01.02.01, US 01.03.01, US 01.04,01 |
| **Participating Actors** | User (Requester) |
| **Goal** | Requester adds a task to their list of tasks |
| **Trigger** | Requester chooses to add a task with their account | 
| **Precondition** | 1. User (Requester) has a title for the task to be added and a brief description of the task to include |
| **Postcondition** | On success, task is added with the status of 'requested' to the Requester's set of tasks |
| **Basic Flow** | 1. System prompts for task name
|                | 2. User (Requester) enters a name for the task
|                | 3. System prompts for a description of the task
|                | 4. User (Requester) enters a brief description |
| **Exceptions** | Upon Constraint violation, System informs the User of the violation and prompts the User to correct the violation |
| **Qualities** |To be implemented.|
| **Constraints** | 2. Task name is required |
|                 | 4. Brief description of the task is required |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### ViewRequestedTasks
| **Use Case 2** | ViewRequestedTasks |
|:--- | :--- |
| **Related User Story** | US 01.01.01, US 01.02.01, US 01.03.01, US 01.04,01 |
| **Participating Actors** | User (Requester) |
| **Goal** | Requester views their list of tasks and their current status |
| **Trigger** | Requester chooses to view their list of tasks | 
| **Precondition** | 1. User (Requester) has a profile/account for their tasks to be associated with |
| **Postcondition** | On success, User is presented with a view of their tasks and their status |
| **Basic Flow** | 1. User chooses to view their requested tasks
|                | 2. System presents the tasks associated with the User along with the status of each request|
| **Exceptions** | User will be presented an empty list if they have no pre-existing tasks |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### EditRequestedTask
| **Use Case 3** | EditRequestedTask |
|:--- | :--- |
| **Related User Story** | US 01.01.01, US 01.02.01, US 01.03.01, US 01.04,01 |
| **Participating Actors** | User (Requester) |
| **Goal** | Requester edits an existing task from their set of requested tasks |
| **Trigger** | Requester chooses to edit a task from their set of requested tasks | 
| **Precondition** | 1. User (Requester) has at least one pre-existing requested task |
| **Postcondition** | On success, specified task to be edited is updated with the changes to the details (task name, description, and status) |
| **Basic Flow** | 1. User chooses a task from their list to edit
|                | 2. User chooses to edit the task from their list
|                | 3. System displays current details of the task while allowing for changes
|                | 4. User makes changes to their desired fields
|                | 5. User (Requester) enters chooses to save the changes
|                | 6. System saves the changes to the User's task |
| **Exceptions** | During editing, upon Constraint violation, System informs the User of the violation and prompts the User to correct the violation before changes can be saved |
| **Qualities** |To be implemented.|
| **Constraints** | 1. User must have at least one existing task to choose |
|                 | 5a. Task name is required, changes cannot be saved if there is no task name |
|                 | 5b. Brief description of the task is required, changes cannot be saved if there is no description |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |






#### SampleFormat
| **Use Case 1** | TestCase |
|:--- | :--- |
| **Related User Story** | Project Problem Description, US XX.XX.XX |
| **Participating Actors** | User? |
| **Goal** | TestCase Goal |
| **Trigger** | UI trigger? Option choice etc. | 
| **Precondition** | 1. Stuff here |
|                  | 2. More stuff? |
| **Postcondition** | Success? |
| **Basic Flow** | 1. Step 1 - Find dead memes
|                | 2. Step 2 - Get ebola and know da wae
|                | 3. Step 3 - ???? 
|                | 4. Step 4 - Profit? |
| **Exceptions** | Errors RIP |
| **Qualities** | Current Status of User Case? ie. In Testing, etc. |
| **Constraints** | 2a. Required for basic flow Step 2 - be alive |
|                 | 2b. Have no vaccine for ebola |
|                 | 4a. T'Challa HYPEEEEE
|                 | 4b. ![From Collider](http://cdn.collider.com/wp-content/uploads/2017/11/black-panther-poster.jpg)|
| **Includes** |Whatever's included|
| **Extends** |Whatever it extends|
| **Related Artifacts** |Other related stuff|
| **Notes** |Copy this for formatting if Use Cases are missing|
| **Open Issues** |For testing stuff|