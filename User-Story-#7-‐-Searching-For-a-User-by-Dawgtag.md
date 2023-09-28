# Description
As a user of DawgHouse, I want to be able to search for another user's account by their dawgtag so that I can easily find and connect with specific users.

# Objective
## Acceptance Criteria:
- Scenario: Searching for a User  
Given I am on the DawgHouse platform,  
When I use a search bar,  
And I type in the dawgtag of another user I want to find,  
Then I should be able to locate and view that user's account.  

# Task Breakdown:
## Frontend:
- Design a search bar and a dedicated search page where users can initiate their searches.
- Implement the search bar within the user interface.

## Backend:
- Develop backend functionality to receive and process the user's search query.
- Query the database to find user accounts with names similar to what the user typed.
- Display the relevant user account(s) in the search results.
