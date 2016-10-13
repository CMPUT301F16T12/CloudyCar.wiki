|UC 03.01.01||
|---|---|
|Use Case Name|Account creation|
|Participating Actors|User|
|Goal|To allow users to create profiles with their contact information and enforce unique usernames|
|Trigger|A user chooses to create a new account|
|Precondition|The user does not have an account|
|Postcondition|The system creates an account for the user|
|Basic Flow|1. User chooses username|
||2. User enters their contact information|
||3. User chooses their password|
||4. User tells system to create account|
||5. System creates accounts for user|
|Exceptions|4. User failed to choose unique username|
||4.1 Show error banner indicating username has been used and return to step 1|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.05.01, US 03.01.01|
|Notes||
|Open Issues||
|Test Cases|[User Profile Tests](https://github.com/CMPUT301F16T12/CloudyCar/blob/master/CloudyCar/app/src/test/java/com/cloudycrew/cloudycar/UserProfileTests.java)|

|UC 03.02.01||
|---|---|
|Use Case Name|Edit Contact information|
|Participating Actors|Users|
|Goal|To edit a user's contact information|
|Trigger|User chooses to edit their contact information|
|Precondition|User has a profile|
|Postcondition|User's profile is updated by the system|
|Basic Flow|1. User chooses to update their profile|
||2. User edits their profile|
||3. User tells system to save their profile|
||4. System updates the user's profile|
|Exceptions||2. The user breaks the requirements for contact information fields|
||2.1 Show error banner indicating what needs to be fixed and return to step 2|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 03.01.01, US 03.02.01|
|Notes||
|Open Issues||
|Test Cases|[User Profile Tests](https://github.com/CMPUT301F16T12/CloudyCar/blob/master/CloudyCar/app/src/test/java/com/cloudycrew/cloudycar/UserProfileTests.java)|

|UC 03.03.01||
|---|---|
|Use Case Name|Retrieve user information from username|
|Participating Actors|Users|
|Goal|To let a user retrieve another user's contact information from only their username|
|Trigger|User chooses to get information about a displayed username|
|Precondition|A user is presented another user's username|
|Postcondition|The system displays the contact information|
|Basic Flow|1. The user is presented another user's username|
||2. The user taps the other user's username|
||3. The contact information for the chosen username is displayed|
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.05.01, US 03.01.01, US 03.03.01|
|Notes||
|Open Issues||
|Test Cases|[User Profile Tests](https://github.com/CMPUT301F16T12/CloudyCar/blob/master/CloudyCar/app/src/test/java/com/cloudycrew/cloudycar/UserProfileTests.java)|