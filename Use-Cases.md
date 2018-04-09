## Table of Contents
1. [AddRequestedTask](Use-Cases#addrequestedtask)
2. [ViewRequestedTasks](Use-Cases#viewrequestedtasks)
3. [EditRequestedTask](Use-Cases#editrequestedtask)
4. [ViewTask](Use-Cases#viewtask)
5. [DeleteRequestedTask](Use-Cases#deleterequestedtask)
6. [AddUserProfile](Use-Cases#adduserprofile)
7. [EditUserProfile](Use-Cases#edituserprofile)
8. [ViewUserProfile](Use-Cases#viewuserprofile)
9. [SearchRequestedTask](Use-Cases#searchrequestedtask)
10. [BidOnTask](Use-Cases#bidontask)
11. [ViewTasksToProvide](Use-Cases#viewtaskstoprovide)
12. [ViewBiddedTasks](Use-Cases#viewbiddedtasks)
13. [AcceptBid](Use-Cases#acceptbid)
14. [DeclineBid](Use-Cases#declinebid)
15. [ProviderViewAssignedTasks](Use-Cases#providerviewassignedtasks)
16. [RequesterViewAssignedTasks](Use-Cases#requesterviewassignedtasks)
17. [SetTaskStatus](Use-Cases#settaskstatus)
18. [SynchronizeTask](Use-Cases#synchronizetask)
19. [ViewMappedTasks](Use-Cases#viewmappedtasks)
20. [RateProvider](Use-Cases#rateprovider)
21. [ImageCollage](Use-Cases#imagecollage)



***


#### AddRequestedTask
| **Use Case 1** | AddRequestedTask |
|:--- | :--- |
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
|                | 6. (Optional) User adds a geo location to the task 
|                | 7. Task status is set to requested by default |
| **Exceptions** | Upon Constraint violation, System informs the User of the violation and prompts the User to correct the violation |
| **Qualities** |To be implemented.|
| **Constraints** | 2a. Task name is required 
|                 | 2b. Task name must be at least within 30 characters in length (maximum length subject to change)
|                 | 4a. Brief description of the task is required
|                 | 4b. Task description must be at least within 300 characters in length (maximum length subject to change)
|                 | 5. Photo size under 65536 bytes in size |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | US 01.01.01, US 01.01.02, US 01.01.03, US 02.02.01 |
| **Notes** |  |
| **Open Issues** |  |

#### ViewRequestedTasks
| **Use Case 2** | ViewRequestedTasks |
|:--- | :--- |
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
| **Related Artifacts** | US 01.02.01 |
| **Notes** |  |
| **Open Issues** |  |

#### EditRequestedTask
| **Use Case 3** | EditRequestedTask |
|:--- | :--- |
| **Participating Actors** | User (Requester) |
| **Goal** | Requester edits an existing task from their set of requested tasks |
| **Trigger** | Requester chooses to edit a task from their set of requested tasks with status requested| 
| **Precondition** | 1. User has a profile/account and is logged in
|                  | 2. User (Requester) has at least one pre-existing requested task with the status requested
|                  | 3. The user's chosen task to edit is of status requested |
| **Postcondition** | On success, specified task to be edited is updated with the changes to the details (task name, description) |
| **Basic Flow** | 1. User chooses a task with the status requested from their list to edit
|                | 2. User chooses to edit the task from their list
|                | 3. System displays current details of the task while allowing for changes
|                | 4. User makes changes to their desired fields
|                | 4a. (Optional) User adds a photo or multiple photos to the task
|                | 4b. (Optional) User adds a geo location to the task 
|                | 5. User (Requester) chooses to save the changes
|                | 6. System saves the changes to the User's task |
| **Exceptions** | During editing, upon Constraint violation, System informs the User of the violation and prompts the User to correct the violation before changes can be saved |
| **Qualities** |To be implemented.|
| **Constraints** | 1a. User must have at least one existing task to choose 
|                 | 1b. The task chosen must have the status requested
|                 | 4a. Task name is required, changes cannot be saved if there is no task name 
|                 | 4b. Task name must be at least within 30 characters in length (maximum length subject to change)
|                 | 4c. Brief description of the task is required, changes cannot be saved if there is no description
|                 | 4d. Task description must be at least within 300 characters in length (maximum length subject to change)
|                 | 4aa. Photo must be of size 65536 bytes or below |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | US 01.03.01, US 09.01.01, US 09.03.01, US 10.01.01 |
| **Notes** |  |
| **Open Issues** |  |

#### ViewTask
| **Use Case 4** | ViewTask |
|:--- | :--- |
| **Participating Actors** | User (Requester/Provider) |
| **Goal** | User views all the details associated with the chosen task in their set of tasks |
| **Trigger** | Requester/Provider chooses a pre-existing task to view all of its associated details | 
| **Precondition** | 1. User has an account/profile and is logged in
|                  | 2. User has at least one pre-existing task requested or to provide |
| **Postcondition** | On success, the User is able to view the details of the specified task, namely the task name, description, status, photos, location, and bids/lowest bid (if any) |
| **Basic Flow** | 1. User chooses a task from their list to view
|                | 2. System displays the chosen task's current name, description, status, and lowest bid (if any)  along with the requester's name, bidders' names, bids, photos, and location |
| **Exceptions** | User will be unable to view a task if they have no pre-existing task as there will be no list to choose tasks from |
| **Qualities** |To be implemented.|
| **Constraints** | 1. User must have at least one pre-existing task to choose |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | US 02.01.01, US 05.05.01, US 09.02.01, US 10.02.01 |
| **Notes** |  |
| **Open Issues** |  |

#### DeleteRequestedTask
| **Use Case 5** | DeleteRequestedTask |
| :--- | :--- |
| **Participating Actors** | User (Requester) |
| **Goal** | Task requested is deleted |
| **Trigger** | User chooses to a chosen task they are requesting | 
| **Precondition** | 1. Requester has pre-existing requested tasks 
|                  | 2. Requester knows which task they want to delete
|                  | 3. User must have an account/username and must be logged in |
| **Postcondition** | Upon success, system deletes the requester's chosen task |
| **Basic Flow** | 1. User chooses a task to delete
|                | 2. User chooses to delete the task by choosing the option to delete
|                | 3. System confirms the user's intention to delete
|                | 4. System prompts that the delete was successful and removes the task |
| **Exceptions** | User will be unable to choose a task to delete when they have no existing task/s |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | US 01.04.01 |
| **Notes** |  |
| **Open Issues** |  |

#### AddUserProfile
| **Use Case 6** | AddUserProfile |
|:--- | :--- |
| **Participating Actors** | User |
| **Goal** | New profile is made for a new User including a unique username and their contact information |
| **Trigger** | User chooses to make a new profile | 
| **Precondition** | 1. User's desired username is unique and available
|                  | 2. User is logged in on their account |
| **Postcondition** | On success, the User is able to create a new profile with their desired username and with their contact information |
| **Basic Flow** | 1. User chooses to make a new profile
|                | 2. System prompts the user to provide a unique username
|                | 3. System prompts the user to provide contact information (email and phone number)
|                | 4. System saves the new profile created along with the contact information |
| **Exceptions** | Upon Constraint violation, the User will be prompted by the system of the violation and asked to correct the error |
| **Qualities** |To be implemented.|
| **Constraints** | 2a. Username chosen must be unique and available
|                 | 2b. Username's length must be within 8 characters (subject to change)
|                 | 3. Contact information cannot be left empty |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | US 03.01.01, US 03.01.02, US 03.01.03 |
| **Notes** |  |
| **Open Issues** |  |

#### EditUserProfile
| **Use Case 7** | EditUserProfile |
|:--- | :--- |
| **Participating Actors** | User |
| **Goal** | User is able to change the contact information associated with their profile |
| **Trigger** | User chooses to update the contact information in their profile | 
| **Precondition** | 1. User has a pre-existing profile with contact information to update 
|                  | 2. User is logged in on their profile |
| **Postcondition** | On success, the User is able to update the contact information on their profile |
| **Basic Flow** | 1. User chooses to update their profile
|                | 2. System prompts the user to provide contact information (email and phone number)
|                | 3. User confirms the contact information and chooses to update the contact information 
|                | 4. System saves the changes to the contact information |
| **Exceptions** |  |
| **Qualities** |To be implemented.|
| **Constraints** | 2. Contact information cannot be left empty |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | US 03.02.01 |
| **Notes** |  |
| **Open Issues** |  |

#### ViewUserProfile
| **Use Case 8** | ViewUserProfile |
|:--- | :--- |
| **Participating Actors** | User |
| **Goal** | User is able to view the contact information and rating associated with a profile/username |
| **Trigger** | User chooses to view the information of a chosen profile | 
| **Precondition** | 1. User has a profile/username and is logged in to their account
|                  | 2. User has a desired existing profile/username to check |
| **Postcondition** | On success, the User is able to view the contact information and rating associated with the selected profile |
| **Basic Flow** | 1. User chooses an existing profile to view
|                | 2. System displays the contact information and rating associated with the profile the User chose to view |
| **Exceptions** |  |
| **Qualities** |To be implemented.|
| **Constraints** | 1. The profile to be viewed by the User must exist |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | US 03.03.01, Wow Factor |
| **Notes** |  |
| **Open Issues** |  |

#### SearchRequestedTask
| **Use Case 9** | SearchRequestedTask |
|:--- | :--- |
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
| **Related Artifacts** | US 04.01.01, US 04.02.01 |
| **Notes** |  |
| **Open Issues** |  |

#### BidOnTask
| **Use Case 10** | BidOnTask |
|:--- | :--- |
| **Participating Actors** | User (Provider), User (Requester) |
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
| **Related Artifacts** | US 05.01.01, US 05.03.01 |
| **Notes** |  |
| **Open Issues** |  |

#### ViewTasksToProvide
| **Use Case 11** | ViewTasksToProvide |
|:--- | :--- |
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
| **Related Artifacts** | US 05.02.01 |
| **Notes** |  |
| **Open Issues** |  |

#### ViewBiddedTasks
| **Use Case 12** | ViewBiddedTasks |
|:--- | :--- |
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
| **Related Artifacts** | US 05.04.01 |
| **Notes** |  |
| **Open Issues** |  |

#### AcceptBid
| **Use Case 13** | AcceptBid |
|:--- | :--- |
| **Participating Actors** | User (Requester), User (Provider) |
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
| **Related Artifacts** | US 05.06.01 |
| **Notes** |  |
| **Open Issues** |  |

#### DeclineBid
| **Use Case 14** | DeclineBid |
|:--- | :--- |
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
| **Related Artifacts** | US 05.07.01 |
| **Notes** |  |
| **Open Issues** |  |

#### ProviderViewAssignedTasks
| **Use Case 15** | ProviderViewAssignedTasks |
| :--- | :--- |
| **Participating Actors** | User (Provider) |
| **Goal** | Provider views a list of tasks assigned with details including accepted bid |
| **Trigger** | Provider chooses to view the list of tasks | 
| **Precondition** | 1. User (Provider) has an account/profile and is logged in |
| **Postcondition** | On success, system displays the list of tasks with the status assigned to the user |
| **Basic Flow** | 1. User chooses to view a list of their assigned tasks
|                | 2. System displays a list of tasks with the status assigned along with all of its information such as provider/requester's username, the title, the status, and the accepted bid for the task |
| **Exceptions** | No assigned tasks will display a message on screen to inform the User |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | US 06.01.01 |
| **Notes** | Possible application of a sort to show priority of either requested tasks or tasks to be provided |
| **Open Issues** |  |

#### RequesterViewAssignedTasks
| **Use Case 16** | RequesterViewAssignedTasks |
| :--- | :--- |
| **Participating Actors** | User (Requester) |
| **Goal** | Requester views a list of tasks assigned with details including accepted bid and status |
| **Trigger** | Requester chooses to view the list of tasks | 
| **Precondition** | 1. User (Requester) has an account/profile and is logged in |
| **Postcondition** | On success, system displays the list of tasks with the status assigned to the user |
| **Basic Flow** | 1. User chooses to view a list of their assigned tasks
|                | 2. System displays a list of tasks with the status assigned along with all of its information such as provider/requester's username, the title, the status, and the accepted bid for the task |
| **Exceptions** | No assigned tasks will display a message on screen to inform the User |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | US 06.02.01 |
| **Notes** | Possible application of a sort to show priority of either requested tasks or tasks to be provided |
| **Open Issues** |  |

#### SetTaskStatus
| **Use Case 17** | SetTaskStatus |
| :--- | :--- |
| **Participating Actors** | User (Requester) |
| **Goal** | Requester sets a task with a status assigned to either done, when its completed, or requested, when it's not completed |
| **Trigger** | Requester selects the status of the task to 'done' or 'requested' from 'assigned' | 
| **Precondition** | 1. User (Requester) has an account/profile and is logged in 
|		   | 2. User (Requester) has a pre-existing task or tasks created
|                  | 3. User (Requester) has requested tasks with the status assigned |
| **Postcondition** | On success, system updates the task's information of its status form 'assigned' to 'done' or 'requested' |
| **Basic Flow** | 1. System displays opportunity to change status of the assigned task
|                | 2. User (Requester) enacts opportunity to change status 'assigned' of the task to either 'done' or 'requested'
|                | 3. System updates status of task once User completes selection. |
| **Exceptions** |  |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | US 07.01.01, US 07.02.01 |
| **Notes** |  |
| **Open Issues** |  |

#### SynchronizeTask
| **Use Case 18** | SynchronizeTask |
| :--- | :--- |
| **Participating Actors** | User (Requester) |
| **Goal** | All tasks that were added within the application while it is offline will update information within the databases. |
| **Trigger** | Application gains internet access from being offline | 
| **Precondition** | 1. User (Requester) has an account/profile and is logged in 
|		   | 2. Application did not have internet access before |
| **Postcondition** | On success, system updates online information using new tasks found from application |
| **Basic Flow** | 1. System checks for application's internet access
|                | 2. User (Requester) allows application's access to the internet
|                | 3. System uploads information to centralized database; updates with newfound tasks in application 
| **Exceptions** |  |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | US 08.01.01 |
| **Notes** |  |
| **Open Issues** |  |

#### ViewMappedTasks
| **Use Case 19** | ViewMappedTasks |
| :--- | :--- |
| **Participating Actors** | User |
| **Goal** | Mapped tasks (of status requested or bidded) are displayed to the User within a 5 km radius |
| **Trigger** | User chooses to view a map of tasks with locations and with the status of requested or bidded | 
| **Precondition** | 1. Map is given permission to access GPS 
|                  | 2. User must have an account/username and must be logged in |
| **Postcondition** | Upon success, system presents the user with a map showing the requested/bidded tasks and their locations |
| **Basic Flow** | 1. User chooses to view a map of tasks
|                | 2. System displays the map of tasks within the User's 5 km radius |
| **Exceptions** | If no task with a mapped location is within the 5km radius, a message will be shown to inform the User |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | US 10.03.01 |
| **Notes** |  |
| **Open Issues** |  |

#### RateProvider
| **Use Case 20** | RateProvider |
| :--- | :--- |
| **Participating Actors** | User (Requester), User (Provider) |
| **Goal** | Requester rates a Provider's service upon completing a task |
| **Trigger** | Upon updating a task to the status done, the user will be prompted to rate the Provider's service | 
| **Precondition** | 1. Requester has pre-existing requested tasks assigned
|                  | 2. A Provider has completed the assigned task
|                  | 3. User must have an account/username and must be logged in |
| **Postcondition** | Upon success, system saves the rating to the Provider's profile |
| **Basic Flow** | 1. A Provider completes a Requester's assigned task
|                | 2. Requester confirms task completion by changing the task status from assigned to done
|                | 3. System prompts the Requester to rate the Provider's service
|                | 4. System saves the Requester's rating to the Provider's profile |
| **Exceptions** |  |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | Wow Factor |
| **Notes** |  |
| **Open Issues** |  |

#### ImageCollage
| **Use Case 21** | ImageCollage |
| :--- | :--- |
| **Participating Actors** | User (Requester) |
| **Goal** | Requester's photos on requested task is displayed as a collage |
| **Trigger** | A requested task has more than one photo | 
| **Precondition** | 1. Requester has pre-existing requested task
|                  | 2. Requester has uploaded photos to the requested task
|                  | 3. User must have an account/username and must be logged in |
| **Postcondition** | Upon success, system saves the rating to the Provider's profile |
| **Basic Flow** | 1. Requester creates a task request
|                | 2. Requester uploads photos for the task
|                | 3. Requester saves the task request
|                | 4. System displays multiple photos for the task as a collage |
| **Exceptions** |  |
| **Qualities** | To be implemented. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** | Wow Factor |
| **Notes** |  |
| **Open Issues** |  |

#### SearchMap
| **Use Case 21** | SearchMap |
| :--- | :--- |
| **Participating Actors** | User (Requester) |
| **Goal** | Requester's types in city to be found anywhere in the world to add a task |
| **Trigger** | Addition of location field when adding a task | 
| **Precondition** | 1. Requester has entered the task creation
|                  | 2. Requester has allowed proper permissions
|                  | 3. User must have an account/username and must be logged in |
|                  | 4. User has location service active on their device |
| **Postcondition** | Upon entered location, map zooms to specified location |
| **Basic Flow** | 1. Requester creates a task |
|                | 2. Requester activates and accepts geolocation permissions |
|                | 3. Requester types in desired location(city), hits the search button |
|                | 4. System zooms to the desired location |
| **Exceptions** |  |
| **Qualities** | Doesn't crash if not found or spelling mistake. |
| **Constraints** | Only cities are working, not business and addresses. |
| **Includes** |  |
| **Extends** | Google API for maps |
| **Related Artifacts** | Wow Factor |
| **Notes** |  |
| **Open Issues** |  |