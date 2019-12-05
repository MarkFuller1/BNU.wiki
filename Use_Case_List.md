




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
**Scope**: GCC Application

**Level**: User Goal

**Primary Actor**: Student

**Stakeholders and Interests**:

 - Student User: 
	 - Wants to view the reviews written by others
 
- **Preconditions**: 
	- The user has logged into the application 
	- other users have written reviews

**Success Guarantee**:  
- User is able to view the reviews written by themselves and others on the site

**Main Success Scenario**:
1. User selects a professor to view.
2. User select a course from that professor to read reviews for
3. User finds a message to respond to and selects the "respond to message" button
4. User responds to message by messaging the user who wrote the review

**Alternative Flows**:
  a. At any time the student closes the application.
  
	1. Interaction Ends; 

  b. At any time system fails. 

    1. User will restart application
     
  c. The student selects course first

	1. The user will select the course they would like to view reivew
	2. The user selects the professor for that course
	3. The user returns to the Main Success step 3.

## Edit Review

**Scope**: GCC Application

**Level**: User Goal

**Primary Actor**: Student

**Stakeholders and Interests**:
 - Student User: 
	  -	Wants to update a review after it has been submitted

**Preconditions**: 
- The user is logged in 
- There user has made a review that they would like to edit

**Success Guarantee**:
 - User is able to edit their review and submit it again, 
 - The updated review will replace the review on the review page 
 - The new review will keep the old review's score

**Main Success Scenario**:
1. User navigates to their profile
2. User selects the review they would like to edit
3. User changes the review and selects the "update review"  


**Alternative Flows**:

  a. At any time the student closes the application.

      1. Interaction ends

  b. At any time system fails. 

      1. The user will restart the application 
        
## Delete Account

**Scope**: GCC Application

**Level**: User Goal

**Primary Actor**: Student

**Stakeholders and Interests**:
 - Student User: 
	 - User want to delete their account

**Preconditions**: 

- The user has an account 

**Success Guarantee**:

- The users account will be removed and logging in will no longer be possible

**Main Success Scenario**:

1. User navigates to profile page 
2.  User selects delete account button
3. User confirms account delete
4. User is logged out

       
## Rate Review

**Scope**: GCC Application

**Level**: User Goal

**Primary Actor**: Student

**Stakeholders and Interests**:
 - Student User: 
 
	  - Wants to mark a review as accurate or inaccurate

**Preconditions**: 

- A review exists
- A user has an account

**Success Guarantee**:

- The user will "upvote" or "downvote" the review, which will increment or decrements the score for all other users to see

**Main Success Scenario**:

1. User navigates to a professors specific review page for a class.
2. User wants to "upvote" or "downvote" a message and selects the corresponding button
3. The score is upvoted or downvoted  

**Alternative Flows**:

  a. At any time the student closes the application.

       - Interaction Terminates

  b. At any time system fails. 

	 - User restarts the interaction
	 
c. The user has already upvoted the review and tries to upvote again

	- The review will not be upvoted
	
d. The user has already downvoted the review and tries to downvote again

	- The review will not be downvoted 
       

## Flag Comment

**Scope**: GCC Application

**Level**: User Goal

**Primary Actor**: Student

**Stakeholders and Interests**:
 - Student User:
	 - Wants to mark a review as inappropriate 
- Admin:
	- Will review the flagged reviews for slanderous, crude, rude, or blatantly false messages.

**Preconditions**: 

- A review exists
- A user exists
- An admin exists

**Success Guarantee**:

- The user will be able to mark any review as inappropriate. The admin will be messaged to determine whether or not the claim is valid 

**Main Success Scenario**:
1. The user navigates to a professors review page
2. The user selects a review to flag and selects the flag button
3. A message is sent to the admin

**Alternative Flows**:

  a. At any time the student closes the application.

       1. Interaction Ends

  b. At any time system fails. 

      1. User restarts the program

 
## Read Review
**Scope**: GCC Application

**Level**: User Goal

**Primary Actor**: Student

**Stakeholders and Interests**:
 - Student User: 
	 - Wants Username and Password to be recognized.
	 - Wants review to be saved for others to view 
	 - Student has valid login credentials
 - **Preconditions**: 
	 - Student has logged in.

**Success Guarantee**:
   - Student is able to read reviews made by other users on the site
   
**Main Success Scenario**:

1. Student loads application. 

2. Student logs in.

3. Student selects professor they would like to review from drop-down menu

4. Student is brought to professors review page

5. Student views review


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

       

## Log Out

## Leave Review
**Scope**: GCC Application

**Level**: User Goal

**Primary Actor**: Student

**Stakeholders and Interests**:
 - Student User: 
	- Wants current session to end
 - **Preconditions**: 
	 - Student has loaded the program.
	 - Student has logged in

**Success Guarantee**:
   - The students session will end and they will be logged out
   
**Main Success Scenario**:

7. Student selects the log out button

