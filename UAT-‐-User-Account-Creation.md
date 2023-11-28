# User Acceptance Testing: Signup
## Test Case 1: Valid Signup
### Objective:
* To verify that users can successfully create an account.
### Steps:
* Open the DawgHouse signup page.
* Enter a valid first name, last name, dawgtag, and password.
* Click the "Join the Pack" button.
### Expected Outcome:
* The user should be redirected to the login page.
### Status:
* Passed
![image](https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/124697781/ce4a948b-5ead-4ff2-97bf-218e570233ab)
![image](https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/124697781/33d8b864-679c-4d52-9c16-595b2d07a6e7)
## Test Case 2: Existing dawgtag
### Objective:
* To ensure that users receive appropriate feedback for dawgtag already existing.
### Steps:
* Open the DawgHouse signup page.
* Enter a dawgtag that already exists.
* Click the "Join the Pack" button.
### Expected Outcome:
* The user should see an error message.
* The user should stay on the signup page.
### Status:
* Passed
![image](https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/124697781/0919ac9c-c96a-4151-b1a8-709016943ef8)
## Test Case 3: Blank input fields
### Objective:
* To verify that the user will receive appropriate feedback for not inputting required information.
### Steps:
* Open the DawgHouse signup page.
* Leave the input fields blank.
* Click the "Join the Pack" button.
### Expected Outcome:
* The user should see an error message.
* The user should stay on the signup page.
### Status:
* Passed
![image](https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/124697781/3ee498ba-5c7b-4c89-a8ab-924cf24d7835)
## Test Case 4: Too common of a password
### Objective:
* To verify that users are not able to input too common of a password.
### Steps:
* Open the DawgHouse signup page.
* Enter in a first name, last name, and a dawgtag.
* Enter in a common password, such as "password", into the password field.
* Click the "Join the Pack" button.
### Expected Outcome:
* The user should see an error message.
* The user should stay on the signup page.
### Status:
* Passed
![image](https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/124697781/51a99381-8143-48b3-a4d0-a438fad647d1)