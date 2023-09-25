# Purpose
As a prospective user of DawgHouse, I want to be able to create a new account so that I can access the platform and its features.

# Objective
## Acceptance Criteria
- Scenario: Account Creation  
Given I am on the account creation page,  
When I input my first name, last name, dawgtag, and password into the respective fields,  
And all criteria for valid input are met,  
Then I should be able to successfully create a new account.  

- Scenario: Successful Account Creation  
Given I have successfully created an account with valid information,  
When I log in with the newly created account credentials,  
Then I should be able to access the platform.  

- Scenario: Invalid Password  
Given I am on the account creation page,
When I input a password that does not meet the password criteria,  
Then I should see an error message indicating that the password does not meet the criteria.  

- Scenario: Dawgtag Already Taken  
Given I am on the account creation page,  
And I enter a dawgtag that is already in use by another user,  
Then I should see an error message indicating that the chosen dawgtag is already taken. 

- Scenario: Required Fields Empty  
Given I am on the account creation page,    
When I submit the form without filling out one or more of the required fields,  
Then I should see an error message indicating that all required fields must be completed.  

# Task Breakdown
## Frontend
- Design the "Create Account" page with a user-friendly interface.  
- Include input fields for the user's first name, last name, dawgtag, and password.  
- Add a "Create Account" button on the page.  

## Backend
- Implement a backend function to validate and process the user's input.
- Check that all required fields are filled out and meet validation criteria.
- Verify password requirements are met.
- Check if the chosen dawgtag is available.
- Store the user's information in the database.
- Link the newly created account with the appropriate user data in the database.


