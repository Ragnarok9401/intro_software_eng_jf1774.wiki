# Puprpose
As a user of DawgHouse, I want to have the ability to log in to my account so that I can access the platform's features and content.

# Objective
## Acceptance Criteria
- Scenario: Account Not Found  
        Given I enter a dawgtag that does not exist in the system,  
        When I attempt to log in,  
        Then I should receive a message displaying, "Invalid credentials. Please try again."

- Scenario: Incorrect Password.   
        Given I enter a valid dawgtag and an incorrect password for my existing account,  
        When I attempt to log in,  
        Then I should see a message displaying, "Invalid credentials. Please try again."

- Scenario: User Registration.   
  Given I do not have an account with DawgHouse,  
  When I visit the login page,  
  Then I should see a "Join" button displayed prominently on the page. Clicking this button redirects the user to the signup page.  

- Scenario: Successful Login.   
  Given I enter correct login credentials (dawgtag and password),  
  When I attempt to log in,  
  Then I should be redirected to the homepage of DawgHouse, granting me access to the platform's content and features.  

# Task Breakdown
## Frontend
- Design the login page with a user-friendly UI.
- Include input fields for dawgtag and password.
- Add a "Log In" button and a "Join" button on the login page.

## Backend
- Implemenet a backend function to validate user login credentials against the database.
- Handle cases where the dawgtag doesn't exist, and display the appropriate error messgae.
- Handle cases where the password is incorrect, and display the appropriate error message.
- Implement the functionality to redirect users to the homepage upon successful login.

 