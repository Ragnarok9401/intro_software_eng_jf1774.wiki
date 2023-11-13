# Account Creation Functionality Test Cases

## Objective
- To ensure the successful creation of user accounts on DawgHouse

## Test Case 1: Successful Account Creation
- Input: Valid username, password, and other required information
- Expected Output: User account should be created successfully, and the user should be redirected to the site's home page.
- Status: Passed
<img width="971" alt="Screenshot 2023-11-13 at 5 10 30 PM" src="https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/98792398/c4e3321e-eb77-4859-ad94-e892a80d5988">
<img width="1430" alt="Screenshot 2023-11-13 at 5 10 47 PM" src="https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/98792398/282346bd-905c-42b7-9d65-7af220ab8f32">



## Test Case 2: Username Availability Check
- Input: Attempt to create an account with an already existing username
- Expected Output: User should receive an error message indicating that the chosen username is already in use, preventing the creation of the account.
- Status: Passed
<img width="1418" alt="Screenshot 2023-11-13 at 5 13 01 PM" src="https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/98792398/39cc519c-0791-47eb-82d1-89b34084c550">
<img width="446" alt="Screenshot 2023-11-13 at 5 13 09 PM" src="https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/98792398/aca5686f-3ebb-4b26-8e18-f1d14a06b1c7">

## Test Case 3: Password Strength Requirements
- Input: Enter a password that does not meet the site's password strength requirements
- Expected Output: User should be prompted with an error message explaining the password requirements, preventing the account creation until a compliant password is entered.
- Status: Passed (Note: Given password was 123456)
<img width="902" alt="Screenshot 2023-11-13 at 5 14 21 PM" src="https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/98792398/1094ccf0-965b-4798-8a32-956daf85b407">
<img width="528" alt="Screenshot 2023-11-13 at 5 14 37 PM" src="https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/98792398/e57758fc-078d-4321-9d6e-e0806577520a">

## Test Case 4: Missing Information
- Input: Leave one or more required fields blank during the account creation process
- Expected Output: User should receive error messages for the missing information and should not be able to proceed with the account creation until all required fields are filled.
- Status: Passed
<img width="879" alt="Screenshot 2023-11-13 at 5 15 55 PM" src="https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/98792398/ccc9f783-eea5-439c-8924-b05a573ff424">

## Test Case 5: Special Characters in Username
- Input: Create an account with a username containing special characters
- Expected Output: The system should allow the use of special characters in the username, and the account should be created successfully.
- Status: Passed
<img width="907" alt="Screenshot 2023-11-13 at 5 16 22 PM" src="https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/98792398/60545cc1-39b5-46e7-b46d-c948e4a0e459">
<img width="480" alt="Screenshot 2023-11-13 at 5 16 30 PM" src="https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/98792398/2514c4ce-3a7c-41db-9423-3c518876d030">
