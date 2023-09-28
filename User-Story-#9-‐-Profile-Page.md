# Description  
As a user of the DawgHouse platform, I want to have a profile page where I can view information about a user and their posted Barks, with interactions available if I am part of the user's pack, so that I can learn more about the user, engage with their Barks, and connect with them if we're in the same pack.

# Objective
## Acceptance Criteria:  
- Scenario: Viewing the Profile Page  
Given I am a user on the DawgHouse platform,  
When I visit a user's profile page,  
Then the profile page should be displayed, showing information about the user and a timeline of their Barks in descending order of time posted.  

- Scenario: Interacting with Barks on the Profile Page  
Given I am on the user's profile page,  
And I am in the user's pack,  
Then I should be able to interact with the Barks on the user's profile page (e.g., treat, yip, howl).  

- Scenario: Viewing Limited Profile  
Given I am on the user's profile page,  
And I am not in the user's pack,  
Then I should see a limited profile view with the option to "sniff" the user, but none of their Barks should be displayed.  

# Task Breakdown:
## Frontend:
 - Design the profile page to display user information and a timeline of Barks.
 - Create two versions of the profile page, one for viewing when the user is in the pack and another for when the user is not.
 - Implement interactions (treat, yip, howl) for Barks on the profile page for users in the pack.  

## Backend Development
- Develop the backend functionality to determine which Barks to display based on the user's network and the user's Barks.
- Implement logic to determine if the viewing user is part of the profile user's pack and display the appropriate profile view.