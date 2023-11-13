# Basic Login Functionality Test Cases

## Objective
- To verify that users can successfully log in with valid credentials

## Test Case 1: Valid Login
- Input: Valid username and password
- Expected Output: User should be successfully logged in and redirected to the home page
- Status: Passed

## Test Case 2: Invalid Login
- Input: Invalid username or password
- Expected Output: User should see an error message and stay on the login page
- Status: Passed

## Test Case 3: Username Case Sensitivity
- Input: A correct username/password combination, but the username has the case of some or all its characters changed
- Expected Output: Usernames should be case sensitive, therefore the user should see and error message and stay on the login page
- Status: Passed

## Test Case 4: Password Case Sensitivity
- Input: A correct username/password combination, but the password has the case of some or all its characters changed
- Expected Output: Passwords should be case sensitive, therefore the user should see and error message and stay on the login page
- Status: Passed
