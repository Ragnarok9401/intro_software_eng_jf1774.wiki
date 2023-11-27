# User Acceptance Testing: Profile Page
## Test Case 1: Logged in user profile page
### Objective:
* To verify that users can successfully see their own profile page.
### Steps:
* Log into DawgHouse.
* Click the "profile" button on the homepage sidebar.
### Expected Outcome:
* The user should be directed to their own profile page.
* The profile page UI should display the user's first name, last name, dawgtag, pack list, bio with an edit option, bark container, and timeline.
### Status:
* Passed
## Test Case 2: 
### Objective: Friend Profile Page
* To ensure that users are able to successfully see their friend's profile page.
### Steps:
* Log into DawgHouse
* Click the "profile" button
* Click on a dawgtag that is in your "pack"
### Expected Outcome:
* The user should be directed to their friend's profile page.
* The profile page UI should display the user's first name, last name, dawgtag, pack list, bio, and friend's timeline.
### Status:
* Passed
## Test Case 3: Non-friend Profile View
### Objective:
* To ensure that users are not able to see non-friend timelines.
### Steps:
* Log into DawgHouse
* Click the "profile" button
* Click on a dawgtag that is in your "pack"
* On your friend's profile page, click on a dawgtag within their pack but not within yours
### Expected Outcome:
* The user should be directed to that user's profile page.
* The profile page UI should display the user's first name, last name, dawgtag, pack list, bio, sniff request button, and a blurred timeline.
### Status:
* Passed

