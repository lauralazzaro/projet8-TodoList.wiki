## Namespace
https://github.com/lauralazzaro/projet8-TodoList/wiki/TaskController-Class/_history
`namespace App\Controller;`   

## Class Description

The `TaskController` class manages actions related to task manipulation in a Symfony application.  
It extends the `AbstractController` class and interacts with the `TaskRepository` for task data.  
Additionally, it uses the `TaskVoter` for access control.

## Class Structure

### Methods  
1. **`listAction(TaskRepository $taskRepository): Response`** 

**Route:** `/tasks`.  
**Name:** `task_list`.  
**Description:** Renders the list of tasks.   
**Parameters:**.     
$taskRepository: An instance of `TaskRepository` for accessing task data.   
**Returns:** Symfony `Response` object.      

2. **`createAction(Request $request, TaskRepository $taskRepository)`**

**Route:** `/tasks/create`.  
**Name:** `task_create`.  
**Description:** Handles the creation of a new task.   
**Parameters:**
$request: Symfony `Request` object.   
$taskRepository: An instance of `TaskRepository` for accessing task data.   
**Returns:** Symfony `Response` object.   

3. **`editAction(Task $task, Request $request, TaskRepository $taskRepository)`**

**Route:** `/tasks/{id}/edit`.   
**Name:** `task_edit`.  
**Description:** Handles the editing of an existing task.   
**Parameters:**.  
`$task`: An instance of the `Task` entity to be edited.   
`$request`: Symfony `Request` object.   
`$taskRepository`: An instance of `TaskRepository` for accessing task data.   
**Returns:** Symfony `Response` object.    

4. **`toggleTaskAction(Task $task, TaskRepository $taskRepository)`**

**Route:** `/tasks/{id}/toggle`   
**Name:** `task_toggle`.  
**Description:** Toggles the completion status of a task.   
**Parameters:**
`$task`: An instance of the `Task` entity to be toggled.   
`$taskRepository`: An instance of `TaskRepository` for accessing task data.   
**Returns:** Symfony `Response` object.   

5. **`deleteTaskAction(Task $task, TaskRepository $taskRepository)`**

**Route:** `/tasks/{id}/delete`.  
**Name:** `task_delete`.  
**Description:** Handles the deletion of an existing task.   
**Parameters:**.  
`$task`: An instance of the Task entity to be deleted.   
`$taskRepository`: An instance of TaskRepository for accessing task data.   
**Returns:** Symfony Response object.   

## Usage

This controller is designed for managing tasks within a Symfony application, providing functionalities such as listing tasks, creating new tasks, editing existing tasks, toggling task completion, and deleting tasks.

## Routes

* `/tasks`: Displays the list of tasks.
* `/tasks/create`: Allows the creation of new tasks.
* `/tasks/{id}/edit`: Enables the editing of existing task details.
* `/tasks/{id}/toggle`: Toggles the completion status of a task.
* `/tasks/{id}/delete`: Allows the deletion of existing tasks.   

## Access Control

Uses the `TaskVoter` for access control when editing or deleting tasks.
