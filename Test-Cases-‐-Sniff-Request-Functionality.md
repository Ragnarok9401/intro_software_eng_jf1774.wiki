# Basic Sniff Request Functionality Test Cases

## Objective: 
* To verify that the sniff request function performs its basic operations correctly.

## Test Case 1: Send Sniff Request
* Input: User A sends sniff request to User B
* Expected Output: User B receives Users A sniff request.
* Status: Passed

## Test Case 2: Accept Sniff Request
* Input: User B accepts the Sniff Request of User A
* Expected Output: Both users are listed under pack list and sniff request disappears.
* Status: Passed

## Test Case 3: Reject Friend Request
* Input: User B declines the Sniff Request of User A
* Expected Output: The sniff request disappears from the page and the users aren’t added to the pack list
* Status: Passed

## Test Case 4: Sniff Request is not accepted or declined.
* Input: User B does not accept or decline User A’s sniff request.
* Expected Output: The sniff request stays on the sniff request page.
* Status: Passed

## Test Case 5: User attempts to send multiple sniff requests to same user.
* Input: User A sends multiple sniff requests to User B at once
* Expected Output: Only one sniff request from a particular user.
* Status: Passed
