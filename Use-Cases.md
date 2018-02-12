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

## Table of Contents
1. [AddRequestedTask](Use-Cases#AddRequestedTask)
2. [ViewRequestedTasks](Use-Cases#ViewRequestedTasks)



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
|                 | 4. Brief description of the task is required|
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### ViewRequestedTasks
| **Use Case 1** | ViewRequestedTasks |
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