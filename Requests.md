|US 01.01.01||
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
|Related Artifacts||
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
|Use Case Name|Check if a ride request was accepted|
|Participating Actors|Rider|
|Goal|To allow a rider to determine if their request was accepted|
|Trigger|Rider chooses to see accepted requests|
|Precondition|Rider wants to see accepted requests|
|Postcondition|Rider has information about their accepted requests|
|Basic Flow|1. Rider chooses to see accepted requests|
||2. System loads all accepted requests|
||3. Rider can browse their accepted active requests|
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
|Precondition|Rider wants to contact |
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

|US 01.06.01||
|---|---|
|Use Case Name|Weird fare thing|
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
|Goal||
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

|US 01.08.01||
|---|---|
|Use Case Name|Choose between drivers who accepted request|
|Participating Actors|Rider|
|Goal||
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
