|UC 01.01.01||
|---|---|
|Use Case Name|Request Ride|
|Participating Actors|Rider|
|Goal|To submit a ride request|
|Trigger|Rider presses the get ride button|
|Precondition|The rider knows the start and end of their route|
|Postcondition|The system sends a ride request|
|Basic Flow|1. System prompts rider to define starting and ending points|
||2. Rider selects starting point|
||3. Rider selects ending point|
||4. System sends request for user|
|Exceptions|1. System fails when attempting to send the request|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.01.01|
|Notes||
|Open Issues||
|Test Cases|1.|

|US 01.02.01||
|---|---|
|Use Case Name|Check current open requests|
|Participating Actors|Rider|
|Goal|To determine what the current requests are open|
|Trigger|Rider chooses to see active requests|
|Precondition|Rider wants to browse their active requests|
|Postcondition|Rider has information about their active request|
|Basic Flow|1. Rider chooses to see active requests|
||2. System loads all active requests|
||3. Rider can browse their current active requests|
|Exceptions|1. Rider has no active requests|
||2. System fails when attempting to retrieve the active requests|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Cases|1.|

|US 01.03.01||
|---|---|
|Use Case Name|Notify Rider when request is accepted|
|Participating Actors|Rider and Driver|
|Goal|To provide the Rider with a notification when their request is accepted by a driver|
|Trigger|A driver accepts a riders request|
|Precondition|The rider has an open request|
|Postcondition|System notifies the rider of the accepted request|
|Basic Flow|1. Driver accepts a riders request|
||2. System sends an email to notify the rider|
|Exceptions|1. System fails when sending the notification email|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Cases|1.|

|US 01.04.01||
|---|---|
|Use Case Name|Cancel a ride|
|Participating Actors|Rider|
|Goal|To cancel a ride request|
|Trigger|Rider pressed cancel ride button|
|Precondition|A rider wants to cancel one of their requests|
|Postcondition|The ride request was canceled|
|Basic Flow|1. Rider chooses a ride they want to cancel|
||2. System cancels the specified ride|
|Exceptions|1. A failure occurs when the system is canceling the ride|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Cases|1.|

|US 01.05.01||
|---|---|
|Use Case Name|Contact driver who accepted a request via phone or email|
|Participating Actors|Rider|
|Goal|To contact the driver who accepted a request|
|Trigger|Rider presses contact button|
|Precondition|The rider has a request accepted by a driver|
|Postcondition|The system provides contact to the driver|
|Basic Flow|1. Rider requests to contact the driver|
||2. System provides rider with the option to contact the driver via phone or email|
||3. System starts a phone call or sends an email depending on the users choice.
|Exceptions|1. The driver contact information is not complete|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Cases|1.|

|US 01.06.01||
|---|---|
|Use Case Name|Weird fare thing (look at this later)|
|Participating Actors|Rider|
|Goal|To cancel an active ride|
|Trigger||
|Precondition||
|Postcondition||
|Basic Flow|1.|
|Exceptions|1.|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Cases|1.|

|US 01.07.01||
|---|---|
|Use Case Name|Confirm completion of request|
|Participating Actors|Rider|
|Goal|To complete a request that was carried out by a driver|
|Trigger|The rider presses the confirm button on a request|
|Precondition|The rider accepted a ride from a driver|
|Postcondition|The ride request is completed|
|Basic Flow|1. Rider selects the ride they want to complete|
||2. The rider indicates that the request is completed|
||3. The system marks the request as completed|
|Exceptions|1. The system fails when completing the request|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Cases|1.|

|US 01.08.01||
|---|---|
|Use Case Name|Select a drivers request acceptance|
|Participating Actors|Rider|
|Goal|Select a single driver to carry out the request|
|Trigger|Rider indicates that they want to select a driver|
|Precondition|The rider has an open request|
|Postcondition|The rider has selected a driver who accepted the request|
|Basic Flow|1. Rider selects a driver out of those who accepted the request|
||2. The system marks the request as accepted by both the rider and selected driver|
|Exceptions|1. The system fails when accepting the request|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes||
|Open Issues||
|Test Cases|1.|
