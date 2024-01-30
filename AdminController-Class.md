## Namespace

`namespace App\Controller;`


## Class Description

The `AdminController` class is responsible for handling administrative actions related to user management in a Symfony application.  
It extends the `AbstractController` class provided by Symfony to leverage its functionalities.

## Class Structure

### Methods
1. **`listAction(UserRepository $userRepository): Response`**

**Route**: `/admin/users`  
**Name**: `admin_user_list`  
**Description**: Renders the user list page for administrators.  
**Parameters**:  
`$userRepository`: An instance of `UserRepository` for accessing user data.  
**Returns**: Symfony `Response` object.  

2. **`createAction(Request $request, UserRepository $userRepository, UserHelper $userHelper, Mailer $mailer): RedirectResponse|Response`**

**Route**: `/admin/users/create`  
**Name**: `admin_user_create`  
**Description**: Handles the creation of a new user by administrators, including form validation and email notification.  
**Parameters**:  
`$request`: Symfony `Request` object.  
`$userRepository`: An instance of `UserRepository` for accessing user data.  
`$userHelper`: An instance of `UserHelper` for user-related functionalities.  
`$mailer`: An instance of `Mailer` for sending emails.  
**Returns**: Symfony `RedirectResponse` or `Response` object.

3. **`editAction(User $user, Request $request, UserRepository $userRepository): RedirectResponse|Response`**

**Route**: `/admin/users/{id}/edit`.  
**Name**: `admin_user_edit`.  
**Description**: Handles the editing of an existing user by administrators, including form validation and role adjustments.   
**Parameters**:  
`$user`: An instance of the `User` entity to be edited.  
`$request`: Symfony `Request` object.  
`$userRepository`: An instance of `UserRepository` for accessing user data.  
**Returns**: Symfony RedirectResponse or Response object.  

## Usage

This controller is intended for managing users with administrative privileges, providing functionalities such as listing users, creating new users, and editing existing user details.

## Routes

* `/admin/users`: Displays the list of users.
* `/admin/users/create`: Allows administrators to create new users.
* `/admin/users/{id}/edit`: Enables administrators to edit existing user details.