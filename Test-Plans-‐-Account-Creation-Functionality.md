# Account Creation Functionality Test Cases

## Objective
- To ensure the successful creation of user accounts on DawgHouse

## Test Case 1: Successful Account Creation
- Input: Valid username, password, and other required information
- Expected Output: User account should be created successfully, and the user should be redirected to the site's home page.
- Status: Passed

## Test Case 2: Username Availability Check
- Input: Attempt to create an account with an already existing username
- Expected Output: User should receive an error message indicating that the chosen username is already in use, preventing the creation of the account.
- Status: Passed

## Test Case 3: Password Strength Requirements
- Input: Enter a password that does not meet the site's password strength requirements
- Expected Output: User should be prompted with an error message explaining the password requirements, preventing the account creation until a compliant password is entered.
- Status: Passed

## Test Case 4: Missing Information
- Input: Leave one or more required fields blank during the account creation process
- Expected Output: User should receive error messages for the missing information and should not be able to proceed with the account creation until all required fields are filled.
- Status: Passed

## Test Case 5: Special Characters in Username
- Input: Create an account with a username containing special characters
- Expected Output: The system should allow the use of special characters in the username, and the account should be created successfully.
- Status: Passed