# User Account Creation Functionality Test Cases

## Objective
* To ensure users are able to create an account successfully.

## Test Case 1: Successful Account Creation
* Input: Fill in all required fields with valid information.
* Expected Output: User account is successfully created, and the user is redirected to the home page.

* Test Status: passed

## Test Case 2: Existing Username
* Input: Attempt to create an account with a username that already exists in the system.
* Expected Output: The system should prompt the user that the chosen username is already taken, and the account creation should not proceed until a unique username is entered.

* Test Status: passed

## Test Case 3: Common Password
* Input: Try to create an account with a common password.
* Expected Output: The system should inform the user that the password is too common and specify the password requirements. The account creation should not proceed until a stronger password is provided.

* Test Status: passed