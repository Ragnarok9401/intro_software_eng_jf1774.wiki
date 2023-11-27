# User Acceptance Testing: Login
## Test Case 1: Valid Login
### Objective:
* To verify that users can successfully log in with valid credentials.
### Steps:
* Open the DawgHouse login page.
* Enter a valid dawgtag and password.
* Click the "Login" button.
### Expected Outcome:
* The user should be redirected to the home page.
### Status:
* Passed
![image](https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/57639802/47677ba8-a28b-427e-b345-821f5d61f85a)
## Test Case 2: Invalid Login
### Objective:
* To ensure that users receive appropriate feedback for invalid login attempts.
### Steps:
* Open the DawgHouse login page.
* Enter an invalid dawgtage or password.
* Click the "Login" button.
### Expected Outcome:
* The user should see an error message.
* The user should stay on the login page.
### Status:
* Passed
![image](https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/57639802/a3091a03-c98f-4185-825c-164cf10aa13c)
## Test Case 3: DawgTag Case Sensitivity
### Objective:
* To verify that the dawgtag are case-sensitive during login
### Steps:
* Open the DawgHouse login page.
* Enter a correct dawgtag but change the case of some or all of its characters.
* Enter a correct password.
* Click the "Login" button.
### Expected Outcome:
* The user should see an error message.
* The user should stay on the login page.
### Status:
* Passed
![image](https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/57639802/6b60397d-26c5-4c5c-9a5d-a26157dac7be)
## Test Case 4: Password Case Sensitivity
### Objective:
* To verify that passwords are case-sensitive during login.
### Steps:
* Open the DawgHouse login page.
* Enter a correct password but change the case of some or all of its characters.
* Enter a correct DawgTag.
* Click the "Login" button.
### Expected Outcome:
* The user should see an error message.
* The user should stay on the login page.
### Status:
* Passed
![image](https://github.com/Ragnarok9401/intro_software_eng_jf1774/assets/57639802/9e4de389-3f69-4ddc-8fd8-6bc59e0269b9)