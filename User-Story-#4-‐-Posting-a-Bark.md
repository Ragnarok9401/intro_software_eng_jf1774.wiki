# Purpose
As a user of DawgHouse, I want to be able to create and share posts called "Barks" so that I can communicate with my followers and share my thoughts or updates.

# Objective
## Acceptance Criteria

- Scenario: Composing a Bark  
Given I am on the home page,  
When I click a "New Bark" button,  
And I type my message into a text box,  
Then I should be able to create a new Bark.  

- Scenario: Posting a Bark  
Given I have typed my message and clicked the "Bark" button,  
Then the Bark should be visible to all users in my pack.  

# Task Breakdown
## Frontend
 - Design the "New Bark" button on the home page.
 - Create the Bark page with a text box for composing messages.  
 - Design the Bark cards that will display Barks on the home page.  

## Backend
 - Implement the backend functionality to display the user's Barks on the pages of those who are in the user's pack.