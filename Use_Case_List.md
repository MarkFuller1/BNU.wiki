



[Page 68 is where I took the format from](http://www.craiglarman.com/wiki/downloads/applying_uml/larman-ch6-applying-evolutionary-use-cases.pdf)
## Make an Account
**Scope**: GCC Application

**Level**: User Goal

**Primary Actor**: Student

**Stakeholders and Interests**:
 - Student User: Wants username and password stored and hashed for security.

**Preconditions**: Student has loaded the site

**Success Guarantee**:Students data is hashed and saved into database. Immediate access to the application is granted.

**Main Success Scenario**:

1. Student loads application. 

2. Student requests a new account.

3. Student enters Username, Password and, email, etc.

4. System updates valid students list with new student.

5. Student Logs in. 

**Alternative Flows**:

  a. At any time the student closes the application.

        1. Interaction ends.

  b. At any time system fails. 

        1. Student will restart application.

  c. While student is on register page, they would like to login with valid credentials(the realized they had an account already)

        1. Student clicks `return to login` and logs in with valid username and password.

  d. Username and password from account creation do not work.

        1. Prompt student to reset password with security question.

            1.1. Student answers security question correctly

                1.1.1. Student resets password.

            1.2. Student does not answer security question correctly

                1.2.1 Student is returned to login page.

## Leave Review
**Scope**: GCC Application

**Level**: User Goal

**Primary Actor**: Student

**Stakeholders and Interests**:
 - Student User: 
	 - Wants Username and Password to be recognized.
	 - Wants review to be saved for others to view 
	 - Student has valid login credentials
 - **Preconditions**: 
	 - Student has loaded the program.

**Success Guarantee**:
   - Student review is made available to other users on the site.
   
**Main Success Scenario**:

1. Student loads application. 

2. Student logs in.

3. Student selects professor they would like to review from drop-down menu

4. Student is brought to professors review page

5. Student writes review

7. Student saves review

**Alternative Flows**:

a. At any time the student closes the application.
	
    1. Interaction ends.

  b. At any time system fails. 

    1. Student will restart application.

c. Student picks wrong professor

    1. Student clicks `back` 
    2. Selects correct professor from drop-down list
    
d. Username and password do not work.

    1. Prompt student to reset password with security question.
      1.1. Student answers security question correctly
        1.1.1. Student resets password.
      1.2. Student does not answer security question correctly
        1.2.1 Student is returned to login page.

## Contact Student
**Scope**: GCC Application

**Level**: User Goal

**Primary Actor**: Student

**Stakeholders and Interests**:
 - Student User: 
	 - Wants Username and Password to be recognized.
	 - Wants review to be saved for others to view 
	 - Wants contact with other Student to be over message board
 - **Preconditions**: 
	 - Student has loaded the program.
	 - Student has valid login credentials

**Success Guarantee**:
   - Student is able to message other Student user (two-way anonymity)
   
**Main Success Scenario**:

1. Student loads application. 

2. Student logs in.

3. Student selects professor they would like to view reviews of

4. Student is brought to professors review page

5. Student selects, `contact reviewer` button

6. Student creates message

7. Student Sends message

8. Opposing student responds to message

9. Message Notification shows up on login of user

**Alternative Flows**:

a. At any time the student closes the application.
	
    1. Interaction ends.

  b. At any time system fails. 

    1. Student will restart application.

c. Student picks wrong professor

    1. Student clicks `back` 
    2. Selects correct professor from drop-down list
    
d. Username and password do not work.

    1. Prompt student to reset password with security question.
      1.1. Student answers security question correctly
        1.1.1. Student resets password.
      1.2. Student does not answer security question correctly
        1.2.1 Student is returned to login page.
## Respond to a Message
#### *Main Success Scenario*
The user clicks on the message board icon on the main page. Selecting the message they want to respond to, they use the messing capability of the application to respond to the message.
#### *Alternative Success Scenario*


## Edit Review
#### *Main Success Scenario*
The user logs in and navigates to their profile where all their reviews are listed. Using the editor, they change the content of their review and save changes.

*Alternative Success Scenario*
The user logs in and navigates to their review by selecting the professor and finding their review under the professors page. Using the editor, they change the content of their review and save changes.

## Delete Account
#### *Main Success Scenario*
While the user is logged in, the user navigates to their user profile settings and select the delete account button. After confirming your selection they are logged out.

#### *Alternative Success Scenario*
## Rate Review
#### *Main Success Scenario*
User logs in with valid credentials. Selects the professor and class to read reviews for. Clicking the up-vote button if the review is accurate will increase the reviews score.
#### *Alternative Success Scenario*
User logs in with valid credentials. Selects the professor and class to read reviews for. Clicking the down-vote button if the review is inaccurate will decrease the reviews score.

## Flag Comment
#### *Main Success Scenario*
User logs in with valid credentials. Selects the professor and class to read reviews for. If a review is inappropriate or uses vulgar language, the users flags it. 
#### *Alternative Success Scenario*

## Read Review
#### *Main Success Scenario*
The user will login with valid credentials. Using the navigation page, selects a professor and the desired class to load reviews for. Reviews load in chronological order. 
#### *Alternative Success Scenario*
User logs in with valid credentials. Using the navigation page, selects a class and the desired professor to load reviews for. Reviews load in chronological order.

## Log Out
#### *Main Success Scenario*
While the user is logged in, the user navigates to their user profile settings and logs out.

#### *Alternative Success Scenario*
The user is automatically logged out when they close the application. 


