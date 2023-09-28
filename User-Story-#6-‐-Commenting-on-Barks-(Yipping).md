# Description
As a user of DawgHouse, I want to be able to leave comments on posts (Barks) by "yipping" them, so that I can engage in conversations, share my thoughts, and interact with other users' content.

# Objective
## Acceptance Criteria
- Scenario: Initiating a Yip  
Given I am viewing a Bark,  
When I click on a "Yip" button located underneath the Bark,  
Then a text box should appear, prompting me to type my comment.  

- Scenario: Posting a Yip    
Given I have typed my comment in the text box and clicked a "Post" button,  
Then my comment (Yip) should be added to the Bark, and it should be visible to others.  

# Task Breakdown
## Frontend
- Design a "Yip" button to be displayed underneath each Bark.  
- Display the "Yip" button underneath Barks on the user interface.  
- Implement a text box for users to type their comments (Yips).  
- Implement a "Post" button to submit the comment.   

## Backend
- Implement the backend functionality to keep track of the Yips for each Bark.  