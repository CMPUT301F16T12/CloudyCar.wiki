|UC 02.01.01||
|---|---|
|Use Case Name|See the status of requests|
|Participating Actors|Users|
|Goal|To see the status of requests which the user is involved in|
|Trigger|The user navigates to their request list|
|Precondition|The user is involved in one or more requests|
|Postcondition|System displays the status of the user's requests|
|Basic Flow|1. User requests the list of requests from the system|
||2. User browses the list of requests they are involved in|
|Exceptions|1. An error occurs while fetching the requests from the system|
||1.1 Display an empty list and a message indicating that the requests could not be loaded|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.01.01, US 01.07.01,  US 01.08.01, US 02.01.01, US 05.01.01, US 08.01.01|
|Notes||
|Open Issues||
|Test Cases|1. The list of requests a user is involved in is populated|
||2. The request list is updated when the user becomes involved in another request|