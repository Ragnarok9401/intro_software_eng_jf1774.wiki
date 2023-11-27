# User Acceptance Testing: Login
## Test Case 1: Valid Login
### Objective:
* To verify that users can successfully log in with valid credentials.
### Steps:
* Open the DawgHouse login page.
* Enter a valid dawgtag and password.
* Click the "Login" button.
### Expected Outcome:
* The user should be redirected to the home page.
### Status:
* Passed
## Test Case 2: Invalid Login
### Objective:
* To ensure that users receive appropriate feedback for invalid login attempts.
### Steps:
* Open the DawgHouse login page.
* Enter an invalid dawgtage or password.
* Click the "Login" button.
### Expected Outcome:
* The user should see an error message.
* The user should stay on the login page.
### Status:
* Passed
## Test Case 3: DawgTag Case Sensitivity
### Objective:
* To verify that the dawgtag are case-sensitive during login
### Steps:
* Open the DawgHouse login page.
* Enter a correct dawgtag but change the case of some or all of its characters.
* Enter a correct password.
* Click the "Login" button.
### Expected Outcome:
* The user should see an error message.
* The user should stay on the login page.
### Status:
* Passed
## Test Case 4: Password Case Sensitivity
### Objective:
* To verify that passwords are case-sensitive during login.
### Steps:
* Open the DawgHouse login page.
* Enter a correct password but change the case of some or all of its characters.
* Enter a correct DawgTag.
* Click the "Login" button.
### Expected Outcome:
* The user should see an error message.
* The user should stay on the login page.
### Status:
* Passed