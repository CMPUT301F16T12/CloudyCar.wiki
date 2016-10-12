|US 03.01.01||
|---|---|
|Use Case Name|Profiles with unique username and contact information|
|Participating Actors|User|
|Goal|To allow users to create profiles with their contact information and enforce unique usernames|
|Trigger|A user's first use of the app|
|Precondition|The user does not have an account/the user has never used the app|
|Postcondition|The user has created an account|
|Basic Flow|1. User chooses username|
||2. User enters their contact information|
||3. User chooses their password|
||4. User clicks make account button|
|Exceptions|1. User cannot communicate with system|
||2. User fails to choose unique username|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.05.01|
|Notes||
|Open Issues||
|Test Cases|1. Attempt to create user with username that already exists|

|US 03.02.01||
|---|---|
|Use Case Name|Contact information is editable|
|Participating Actors|Users|
|Goal|To edit a user's contact information|
|Trigger|User clicks the edit profile button|
|Precondition|User has a profile|
|Postcondition|User's profile is updated|
|Basic Flow|1. User clicks the edit profile button|
||2. User edits their profile|
||3. User clicks save profile button|
||4. User's updated profile is sent to the system|
|Exceptions|1. The system fails to receive the update|
||2. The user breaks the requirements for contact information fields|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 03.01.01|
|Notes||
|Open Issues||
|Test Cases|1. Updating a user profile and then retrieving the profile from the server and comparing it to the locally updated profile|

|US 03.03.01||
|---|---|
|Use Case Name|Retrieve user information from username|
|Participating Actors|Users|
|Goal|To let a user retrieve another user's contact information from only their username|
|Trigger|User taps a displayed username|
|Precondition|A user is presented another user's username|
|Postcondition|The contact information of a user is displayed to another user|
|Basic Flow|1. The user is presented another user's username|
||2. The user taps the other user's username|
||3. The contact information for the tapped username is displayed|
|Exceptions|1. Cannot retrieve user information from the system|
||2. The tapped user no longer exists in the system|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.05.01, US 03.01.01|
|Notes||
|Open Issues||
|Test Cases|1. Query the system for an entire user from only a username string|