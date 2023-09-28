# Purpose
As a user of DawgHouse, I want to be able to engage with a post (bark) by giving it a treat to indicate I like the content.

# Objective
## Acceptance Criteria
- Scenario: Giving a Treat  
Given I am viewing a Bark,  
When I click a "Give a Treat" button located underneath the Bark,  
Then the number of treats for that Bark should increase.  

- Scenario: Taking Back a Treat  
Given I have previously given a treat to a Bark,  
When I click the "Give a Treat" button again,  
Then the number of treats for that Bark should decrease, and I should be able to take back my treat.  

# Task Breakdown
## Frontend
- Design a "Give a Treat" button to be displayed underneath each Bark.
- Display the "Give a Treat" button underneath Barks on the user interface.
- Display the number of treats a Bark has received.

## Backend
- Implement the backend functionality to keep track of the number of treats each Bark has received.