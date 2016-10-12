|US 05.01.01||
|---|---|
|Use Case Name|Acceptance of request|
|Participating Actors|Driver|
|Goal|Driver can accept a request where he agrees with the terms of the ride and the payment offered|
|Trigger|Driver clicks the accept request button|
|Precondition|There are open requests for the driver to accept|
|Postcondition|The request enters the accepted state and is kicked back to the rider for confirmation|
|Basic Flow|1. A driver sees an open request he wants to accept|
||2. The driver clicks the accept request button|
||3. The app notifies the system that the driver accepted the request|
|Exceptions|1. The driver is not connected to the system -- the acceptance is sent once connectivity is regained|
||2. There are no open requests to accept|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 08.04.01|
|Notes||
|Open Issues||
|Test Cases|1.|

|US 05.02.01||
|---|---|
|Use Case Name|Listing of accepted requests|
|Participating Actors|Driver|
|Goal|To display the driver information on requests they have accepted but have not begun or completed|
|Trigger|Driver opens the list of accepted requests|
|Precondition|Driver has accepted a request which is still awaiting confirmation|
|Postcondition|Driver sees a list of accepted requests awaiting confirmation|
|Basic Flow|1. Driver opens the list of accepted requests|
|Exceptions|1. Driver has no accepted requests which are awaiting confirmation|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 05.01.01|
|Notes||
|Open Issues||
|Test Cases|1.|

|US 05.03.01||
|---|---|
|Use Case Name|Visible acceptance|
|Participating Actors|Uers|
|Goal|To let the driver see when his accepted offer is confirmed by a rider|
|Trigger|A rider confirms a driver's accepted request|
|Precondition|A driver has accepted a request|
|Postcondition|The driver can see that his accepted request was confirmed|
|Basic Flow|1. A driver accepts a request|
||2. A rider confirms that driver|
||3. The driver is given visual feedback that the request was confirmed|
|Exceptions|1. The driver does not have connectivity to the system|
||2. The rider does not have connectivity to the system|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.05.01, US 01.07.01, US 05.04.01|
|Notes||
|Open Issues||
|Test Cases|1.|

|US 05.04.01||
|---|---|
|Use Case Name|Ride offer acceptance notification|
|Participating Actors|Users|
|Goal|To give the driver real time notification of confirmed requests, even if he is outside of the app|
|Trigger|A rider confirms a driver's accepted request|
|Precondition|The driver has accepted a request|
|Postcondition|The driver now has an e-mail notifying him of the confirmed request|
|Basic Flow|1. A driver accepts a request|
||2. A rider confirms that driver|
||3. The driver is sent an e-mail to notify him of the confirmed request|
|Exceptions|1. The rider does not have connectivity|
||2. The driver does not have connectivity|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.05.01, US 01.07.01, US 05.03.01|
|Notes||
|Open Issues||
|Test Cases|1.|