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

## Test Case 5: Login After Username Change
- Input: After an admin uses the admin dashboard to change a user's username, attempt to login using the new username with the same password, and the old username with the same password
- Expected Output: The new username/password combination should allow the user to successfully login while the old username/password combination should present an error
- Status: Not yet tested