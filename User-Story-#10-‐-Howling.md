# Description
As a user of the DawgHouse platform, I want to be able to share (Howl) a friend's Bark that I find interesting or want to repost, so that I can spread content I enjoy and give credit to the original poster.

# Objective
## Acceptance Criteria:
- Scenario: Sharing (Howling) a Bark  
Given I am on my homepage and I see a friend's Bark,  
When I click a "Howl" button located underneath the Bark,  
And I confirm the action,  
Then the Bark should appear in my own timeline with a special status indicating that it has been "Howled."  
And the special status should include a link to the original poster's profile (Dawgtag) that I can click to go to that user's profile page.  

# Task Breakdown:
## Frontend
 - Design a "Howl" button to be displayed underneath each Bark.
 - Design the special bark view with the howl indication

# Backend
- Implement the backend functionality to post the shared Bark to the user's timeline with a special status indicating it was "Howled."
- Implement logic to redirect user to original poster's profile if the dawgtag is clicked in the status.  

