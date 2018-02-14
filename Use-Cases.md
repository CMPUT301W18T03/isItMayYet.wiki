## Table of Contents
0000. [SampleFormat](Use-Cases#sampleformat)
1. [AddRequestedTask](Use-Cases#addrequestedtask)
2. [ViewRequestedTasks](Use-Cases#viewrequestedtasks)
3. [EditRequestedTask](Use-Cases#editrequestedtask)
4. [ViewTask](Use-Cases#viewtask)
5. [ChangeTaskStatus](Use-Cases#changetaskstatus)
6. [AddUserProfile](Use-Cases#adduserprofile)
7. [EditUserProfile](Use-Cases#edituserprofile)
8. [ViewUserProfile](Use-Cases#viewuserprofile)
9. [SearchRequestedTask](Use-Cases#searchrequestedtask)
10. [BidOnTask](Use-Cases#bidontask)
11. [ViewTasksToProvide](Use-Cases#viewtaskstoprovide)
12. [ViewBiddedTasks](Use-Cases#viewbiddedtasks)
13. [AcceptBid](Use-Cases#acceptbid)
14. [DeclineBid](Use-Cases#declinebid)

15. [ViewTaskList](Use-Cases#viewtasklist)

16. [SetTaskStatus](Use-Cases#settaskstatus)

17. [SynchronizeTask](Use-Cases#synchronizetask)

18. [SetPicture](Use-Cases#setpicture)
19. [ViewPicture](Use-Cases#viewpicture)

20. [SetLocation](Use-Cases#setlocation)
21. [ViewLocation](Use-Cases#viewlocation)
22. [ViewTaskMapInterface](Use-Cases#viewtaskmapinterface)



***


#### AddRequestedTask
| **Use Case 1** | AddRequestedTask |
|:--- | :--- |
| **Related User Story** | US 01.01.01, US 01.02.01, US 01.03.01, US 01.04,01, US 09.01.01, US 09.03.01, US 10.01.01 |
| **Participating Actors** | User (Requester) |
| **Goal** | Requester adds a task to their list of tasks |
| **Trigger** | Requester chooses to add a task with their account | 
| **Precondition** | 1. User has an account/profile and is logged in
|                  | 2. User (Requester) has a title for the task to be added and a brief description of the task to include |
| **Postcondition** | On success, task is added with the status of 'requested' to the Requester's set of tasks |
| **Basic Flow** | 1. System prompts for task name
|                | 2. User (Requester) enters a name for the task
|                | 3. System prompts for a description of the task
|                | 4. User (Requester) enters a brief description 
|                | 5. (Optional) User adds a photo or multiple photos to the task
|                | 6. (Optional) User adds a geo location to the task |
| **Exceptions** | Upon Constraint violation, System informs the User of the violation and prompts the User to correct the violation |
| **Qualities** |To be implemented.|
| **Constraints** | 2. Task name is required |
|                 | 4. Brief description of the task is required
|                 | 5. Photo size under 65536 bytes in size |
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
| **Precondition** | 1. User (Requester) has a profile/account for their tasks to be associated with and is logged in |
| **Postcondition** | On success, User is presented with a view of their tasks and their status |
| **Basic Flow** | 1. User chooses to view their requested tasks
|                | 2. System presents the tasks associated with the User along with the status of each request|
| **Exceptions** | User will be presented an empty list if they have no pre-existing tasks and therefore unable to view tasks |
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
| **Precondition** | 1. User has a profile/account and is logged in
|                  | 2. User (Requester) has at least one pre-existing requested task |
| **Postcondition** | On success, specified task to be edited is updated with the changes to the details (task name, description, and status) |
| **Basic Flow** | 1. User chooses a task from their list to edit
|                | 2. User chooses to edit the task from their list
|                | 3. System displays current details of the task while allowing for changes
|                | 4. User makes changes to their desired fields
|                | 5. User (Requester) chooses to save the changes
|                | 6. System saves the changes to the User's task |
| **Exceptions** | During editing, upon Constraint violation, System informs the User of the violation and prompts the User to correct the violation before changes can be saved |
| **Qualities** |To be implemented.|
| **Constraints** | 1. User must have at least one existing task to choose |
|                 | 4a. Task name is required, changes cannot be saved if there is no task name |
|                 | 4b. Brief description of the task is required, changes cannot be saved if there is no description |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### ViewTask
| **Use Case 4** | ViewTask |
|:--- | :--- |
| **Related User Story** | US 05.05.01, US 02.01.01, US 02.02.01, US 01.XX.XX, US 09.02.01, US 10.02.01 |
| **Participating Actors** | User (Requester/Provider) |
| **Goal** | User views all the details associated with the chosen task in their set of tasks |
| **Trigger** | Requester/Provider chooses a pre-existing task to view all of its associated details | 
| **Precondition** | 1. User has an account/profile and is logged in
|                  | 2. User has at least one pre-existing task requested or to provide |
| **Postcondition** | On success, the User is able to view the details of the specified task, namely the task name, description, status, and lowest bid (if any) |
| **Basic Flow** | 1. User chooses a task from their list to view
|                | 2. System displays the chosen task's current name, description, status, and lowest bid (if any)  along with the requester's name, bidders' names, bids, photos, and location |
| **Exceptions** | User will be unable to view a task if they have no pre-existing task as there will be no list to choose tasks from |
| **Qualities** |To be implemented.|
| **Constraints** | 1. User must have at least one pre-existing task to choose |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### ChangeTaskStatus
| **Use Case 5** | ChangeTaskStatus |
|:--- | :--- |
| **Related User Story** | US 02.01.01, US 02.02.01, US 01.XX.XX, US 07.01.01, US 07.02.01 |
| **Participating Actors** | User (Requester/Provider) |
| **Goal** | User changes the task's status to requested, bidded, assigned, or done |
| **Trigger** | Requester/Provider chooses a pre-existing task to change its status | 
| **Precondition** | 1. User has an account/profile and is logged in
|                  | 2. User has at least one pre-existing task requested or to provide |
| **Postcondition** | On success, the User is able to change the task's status |
| **Basic Flow** | 1. User chooses a task from their list to view
|                | 2. System displays the chosen task's current name, description, status, and lowest bid (if any)
|                | 3. User chooses to change the task's status
|                | 3a. Requester chooses to change the task's status to bidded, or assigned
|                | 3b. Provider chooses to change the task's status to requested, or done 
|                | 4. System saves the changes to the task's status |
| **Exceptions** | User will be unable to change a task's status if they have no pre-existing task as there will be no list to choose tasks from |
| **Qualities** |To be implemented.|
| **Constraints** | 1. User must have at least one pre-existing task to choose |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### AddUserProfile
| **Use Case 6** | AddUserProfile |
|:--- | :--- |
| **Related User Story** | US 03.01.01, US 03.02.01, US 03.03.01 |
| **Participating Actors** | User |
| **Goal** | New profile is made for a new User including a unique username and their contact information |
| **Trigger** | User chooses to make a new profile | 
| **Precondition** | 1. User's desired username is unique and available
|                  | 2. User is logged in on their account |
| **Postcondition** | On success, the User is able to create a new profile with their desired username and with their contact information |
| **Basic Flow** | 1. User chooses to make a new profile
|                | 2. System prompts the user to provide a unique username
|                | 3. System prompts the user to provide contact information 
|                | 4. System saves the new profile created along with the contact information |
| **Exceptions** | Upon Constraint violation, the User will be prompted by the system of the violation and asked to correct the error |
| **Qualities** |To be implemented.|
| **Constraints** | 2. Username chosen must be unique and available
|                 | 3. Contact information cannot be left empty |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### EditUserProfile
| **Use Case 7** | EditUserProfile |
|:--- | :--- |
| **Related User Story** | US 03.01.01, US 03.02.01, US 03.03.01 |
| **Participating Actors** | User |
| **Goal** | User is able to change the contact information associated with their profile |
| **Trigger** | User chooses to update the contact information in their profile | 
| **Precondition** | 1. User has a pre-existing profile with contact information to update 
|                  | 2. User is logged in on their profile |
| **Postcondition** | On success, the User is able to update the contact information on their profile |
| **Basic Flow** | 1. User chooses to update their profile
|                | 2. System prompts the user to provide contact information
|                | 3. User confirms the contact information and chooses to update the contact information 
|                | 4. System saves the changes to the contact information |
| **Exceptions** |  |
| **Qualities** |To be implemented.|
| **Constraints** | 2. Contact information cannot be left empty |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### ViewUserProfile
| **Use Case 8** | ViewUserProfile |
|:--- | :--- |
| **Related User Story** | US 03.01.01, US 03.02.01, US 03.03.01 |
| **Participating Actors** | User |
| **Goal** | User is able to view the contact information associated with a profile/username |
| **Trigger** | User chooses to view the contact information of a chosen profile | 
| **Precondition** | 1. User has a profile/username and is logged in to their account
|                  | 2. User has a desired existing profile/username to check |
| **Postcondition** | On success, the User is able to view the contact information associated with the selected profile |
| **Basic Flow** | 1. User chooses an existing profile to view
|                | 2. System displays the contact information associated with the profile the User chose to view |
| **Exceptions** |  |
| **Qualities** |To be implemented.|
| **Constraints** | 1. The profile to be viewed by the User must exist |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### SearchRequestedTask
| **Use Case 9** | SearchRequestedTask |
|:--- | :--- |
| **Related User Story** | US 04.01.01, US 04.02.01, US 01.XX.XX, US 02.XX.XX |
| **Participating Actors** | User (Provider) |
| **Goal** | Provider is able to search for tasks with the status requested or bidded wherein the provided keywords are present within the task's description |
| **Trigger** | Provider chooses to search tasks | 
| **Precondition** | 1. Provider has an account/profile and is logged in |
| **Postcondition** | On success, the Provider is able to view a filtered list of requested/bidded tasks with the provided keywords within their task description |
| **Basic Flow** | 1. User (Provider) chooses to make a search
|                | 2. System prompts the User to provide keyword or keywords
|                | 3. System displays all requested/bidded tasks with the keywords present in their description with all its details such as its requester's username, the title, the status, and the lowest bid (if any) |
| **Exceptions** |  |
| **Qualities** |To be implemented.|
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### BidOnTask
| **Use Case 10** | BidOnTask |
|:--- | :--- |
| **Related User Story** | US 05.01.01, US 05.02.01, US 05.03.01, US 05.04.01, US 05.05.01, US 05.06.01, US 05.07.01, US 01.XX.XX, US 02.XX.XX, US 04.XX.XX |
| **Participating Actors** | User (Provider) |
| **Goal** | Provider is able to bid on tasks with the status requested or bidded with the monetary amount they provide |
| **Trigger** | Provider chooses a task to bid on | 
| **Precondition** | 1. Provider has an account/profile and is logged in
|                  | 2. Task chosen is of status requested or bidded |
| **Postcondition** | On success, the Provider is able to bid on their chosen task |
| **Basic Flow** | 1. User (Provider) chooses to make a bid on a chosen task
|                | 2. System prompts the User to provide the monetary amount they want to bid on the task
|                | 2a. System prompts the User of bid success
|                | 3. System saves the bid and the User's information on the task
|                | 4. System informs task requester of the bid made |
| **Exceptions** | On Constraint, User is informed of the error and is asked to correct it |
| **Qualities** |To be implemented.|
| **Constraints** | 1. Task must be of requested or bidded status |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### ViewTasksToProvide
| **Use Case 11** | ViewTasksToProvide |
|:--- | :--- |
| **Related User Story** | US 05.01.01, US 05.02.01, US 05.03.01, US 05.04.01, US 05.05.01, US 05.06.01, US 05.07.01, US 01.XX.XX, US 02.XX.XX, US 04.XX.XX |
| **Participating Actors** | User (Provider) |
| **Goal** | Provider is able to view a list of requested/bidded tasks wherein the User made bids |
| **Trigger** | Provider chooses to view the tasks where they have made bids | 
| **Precondition** | 1. Provider has an account/profile and is logged in
|                  | 2. Provider has previously made a bid on at least one requested task |
| **Postcondition** | On success, the Provider is given a list of tasks and all of its details such as its requester's username, the title, the status, the lowest bid so far (if any), and the Provider's bid |
| **Basic Flow** | 1. User (Provider) chooses to view the requested/bidded tasks wherein the User made bids
|                | 2. System lists the tasks and displays its requester's username, the title, the status, the lowest bid so far (if any), and the Provider's bid |
| **Exceptions** | On Constraint, User is informed of the error |
| **Qualities** |To be implemented.|
| **Constraints** | 1. Provider must have pre-existing bids |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### ViewBiddedTasks
| **Use Case 12** | ViewBiddedTasks |
|:--- | :--- |
| **Related User Story** | US 05.01.01, US 05.02.01, US 05.03.01, US 05.04.01, US 05.05.01, US 05.06.01, US 05.07.01, US 01.XX.XX, US 02.XX.XX, US 04.XX.XX |
| **Participating Actors** | User (Requester) |
| **Goal** | User (Requester) is able to view a list of their tasks which have been bidded on and have the bidded status |
| **Trigger** | User chooses to view the tasks they have requested and are currently with the status of bidded | 
| **Precondition** | 1. User has an account/profile and is logged in
|                  | 2. Requester has bids on at least one requested task |
| **Postcondition** | On success, the Requester is given a list of tasks and all of its details such as its bidders' usernames, the lowest bid so far (if any), and the bidders' bids |
| **Basic Flow** | 1. User (Requester) chooses to view the requested/bidded tasks wherein the Providers have made bids
|                | 2. System displays list of tasks and displays its bidders' usernames, the bids, and the lowest bid so far. |
| **Exceptions** | On Constraint, User is informed of the error |
| **Qualities** |To be implemented.|
| **Constraints** | 1. Requester must have pre-existing requested tasks with bids |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### AcceptBid
| **Use Case 13** | AcceptBid |
|:--- | :--- |
| **Related User Story** | US 05.01.01, US 05.02.01, US 05.03.01, US 05.04.01, US 05.05.01, US 05.06.01, US 05.07.01, US 01.XX.XX, US 02.XX.XX, US 04.XX.XX |
| **Participating Actors** | User (Requester) |
| **Goal** | User (Requester) accepts the bid and assigns the task to the Provider |
| **Trigger** | User chooses a bid and accepts the bid | 
| **Precondition** | 1. User has an account/profile and is logged in
|                  | 2. Requester has bids on at least one requested task |
| **Postcondition** | On success, the Requester's requested task is assigned to a Provider as their bid is accepted for the task |
| **Basic Flow** | 1. User (Requester) chooses to view the desired bid from the bids on a requested task
|                | 2. System saves the bid and assigns the task to the successful bidder (Provider) |
| **Exceptions** | On Constraint, User is informed of the error |
| **Qualities** |To be implemented.|
| **Constraints** | 1. Requester must have pre-existing requested tasks with bids |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### DeclineBid
| **Use Case 14** | DeclineBid |
|:--- | :--- |
| **Related User Story** | US 05.01.01, US 05.02.01, US 05.03.01, US 05.04.01, US 05.05.01, US 05.06.01, US 05.07.01, US 01.XX.XX, US 02.XX.XX, US 04.XX.XX |
| **Participating Actors** | User (Requester) |
| **Goal** | User (Requester) declines a bid and removes it from the bids on the requested task |
| **Trigger** | User chooses a bid and declines the bid | 
| **Precondition** | 1. User has an account/profile and is logged in
|                  | 2. Requester has bids on at least one requested task |
| **Postcondition** | On success, the bid is removed from the requested task's bids |
| **Basic Flow** | 1. User (Requester) chooses to view the desired bid to decline
|                | 2. System removes the bid and the bidder (Provider) from the requested task |
| **Exceptions** | On Constraint, User is informed of the error |
| **Qualities** |To be implemented.|
| **Constraints** | 1. Requester must have pre-existing requested tasks with bids |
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

#### ViewTaskList
| **Use Case 15** | ViewTaskList |
| :--- | :--- |
| **Related User Story** | US 06.01.01, US 06.02.01, ... |
| **Participating Actors** | User (Provider or Requester) |
| **Goal** | Provider views a list of tasks assigned with details including accepted bid |
|	| Requester view a list of tasks assigned with details including accepted bid and status |
| **Trigger** | Provider or Requestor chooses to view the list of tasks | 
| **Precondition** | 1. User (Provider or Requestor) has an account/profile and is logged in |
| **Postcondition** | On success, system waits for user input |
| **Basic Flow** | 1. System prompts for task list
|                | 2. User (Provider or Requester) enacts opportunity for task list
|                | 3. System displays a list of tasks with its information and await user input
| **Exceptions** |  |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### SetTaskStatus
| **Use Case 16** | SetTaskStatus |
| :--- | :--- |
| **Related User Story** | US 07.01.01, US 07.02.01,  ... |
| **Participating Actors** | User (Requester) |
| **Goal** | Requester sets a task with a status of either done, when its completed, or requested, when its not completed |
| **Trigger** | Requestor selects the status of the task to 'done' or 'requested' | 
| **Precondition** | 1. User (Requestor) has an account/profile and is logged in |
|		| 2. User (Requestor) has a task created |
| **Postcondition** | On success, system updates the task's information of its status to 'done' or 'requested' |
| **Basic Flow** | 1. System displays opportunity to change status of the task
|                | 2. User (Requester) enacts opportunity to change status of the task of either 'done' or 'requested'
|                | 3. System updates status of task once User completes selection.
| **Exceptions** |  |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### SynchronizeTask
| **Use Case 17** | SynchronizeTask |
| :--- | :--- |
| **Related User Story** | US 08.01.01,  ... |
| **Participating Actors** | User (Requester) |
| **Goal** | All tasks that was added within the application when it is offline will update information within the databases. |
| **Trigger** | Appliction gains internet access from no internt access | 
| **Precondition** | 1. User (Requestor) has an account/profile and is logged in |
|		| 2. Application did not have internet access before |
| **Postcondition** | On success, system updates online information using new tasks found from application |
| **Basic Flow** | 1. System checks for application's internet access
|                | 2. User (Requester) allows application's access to the internet
|                | 3. System uploads information to centralized database; updates with newfound tasks in application 
| **Exceptions** |  |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

#### SetPicture
| **Use Case 18** | SetPicture |
| :--- | :--- |
| **Related User Story** | US 09.01.01,  ... |
| **Participating Actors** | User (Requester) |
| **Goal** | Set the task's picture. |
| **Trigger** | User (Requestor) selects picture to set to task | 
| **Precondition** | 1. User (Requestor) has an account/profile and is logged in |
| **Postcondition** | On success, program sets picture to be associated with task |
| **Basic Flow** | 1. System displays opportunity to set picture on task
|                | 2. User (Requester) enacts opportunity and selects picture to set
|                | 3. System saves and associates picture to the task at hand 
| **Exceptions** | Picture must be under 65536 bytes in size |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |
