# User Acceptance Testing: Signup
## Test Case 1: Valid Signup
### Objective:
* To verify that users can successfully create an account.
### Steps:
* Open the DawgHouse signup page.
* Enter a valid first name, last name, dawgtag, and password.
* Click the "Join the Pack" button.
### Expected Outcome:
* The user should be redirected to the login page.
### Status:
* Passed

## Test Case 2: Existing dawgtag
### Objective:
* To ensure that users receive appropriate feedback for dawgtag already existing.
### Steps:
* Open the DawgHouse signup page.
* Enter a dawgtag that already exists.
* Click the "Join the Pack" button.
### Expected Outcome:
* The user should see an error message.
* The user should stay on the signup page.
### Status:
* Passed
## Test Case 3: Blank input fields
### Objective:
* To verify that the user will receive appropriate feedback for not inputting required information.
### Steps:
* Open the DawgHouse signup page.
* Leave the input fields blank.
* Click the "Join the Pack" button.
### Expected Outcome:
* The user should see an error message.
* The user should stay on the signup page.
### Status:
* Passed
## Test Case 4: Too common of a password
### Objective:
* To verify that users are not able to input too common of a password.
### Steps:
* Open the DawgHouse signup page.
* Enter in a first name, last name, and a dawgtag.
* Enter in a common password, such as "password", into the password field.
* Click the "Join the Pack" button.
### Expected Outcome:
* The user should see an error message.
* The user should stay on the signup page.
### Status:
* Passed