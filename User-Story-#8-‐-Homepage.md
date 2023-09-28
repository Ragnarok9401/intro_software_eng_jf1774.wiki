# Description
As a user of the DawgHouse platform, I want to have a homepage that displays relevant content and interactions so that I can easily engage with my own and my friends' Barks, post new content, and discover new connections.

# Objective
## Acceptance Criteria:

- Scenario: Loading the Homepage  
Given I am a logged-in user,  
When I log in,  
Then the homepage should be loaded.  

- Scenario: Displaying Barks on the Homepage  
Given I am on the homepage,  
And I have posted Barks,  
And I have friends in my pack,  
Then the homepage feed should display my Barks and my friends' Barks in descending order of the time they were posted.  

- Scenario: Posting a New Bark  
Given I am on the homepage,  
And at the top of the feed, there is a text bar,  
When I type a new Bark and submit it,  
Then the new Bark should be posted and displayed on the homepage.  

- Scenario: Adding Friends  
Given I am on the homepage,  
And at the end of the feed, there is a link,  
When I click on the link,  
Then I should be directed to the search page where I can add more friends, and the link text can say something like "Hungry for more? Sniff new friends!"  

- Scenario: Empty Timeline  
Given I am on the homepage,  
And my timeline is empty (no Barks from me or my friends),  
Then a message should be displayed, offering options to post a new Bark or navigate to the search page to add friends.  

# Task Breakdown:
## Frontend:
- Design the homepage with the feed displaying Barks in descending order.
- Implement the text bar at the top of the feed for posting new Barks.
- Include a link at the end of the feed for adding friends.

## Backend Development
- Develop the backend functionality to determine which Barks to display based on the user's network and their own Barks.
- Implement the logic to display the appropriate message when the timeline is empty.