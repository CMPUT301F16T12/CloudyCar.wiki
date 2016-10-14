|UC 05.01.01||
|---|---|
|Use Case Name|Acceptance of request|
|Participating Actors|Driver|
|Goal|Driver can accept a request where he agrees with the terms of the ride and the payment offered|
|Trigger|Driver chooses to accept a request|
|Precondition|There are open requests for the driver to accept|
|Postcondition|The system moves the request to the accepted state|
|Basic Flow|1. A driver chooses open request he wants to accept|
||2. The driver tells the system to accept the request|
||3. The system moves the request to the accepted state|
|Exceptions|2. The driver is not connected to the system|
||2.1 The acceptance is sent once connectivity is regained|
||3. The request has already been confirmed for another driver by the rider|
||3.1 The system removes the request from this driver's list|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 05.01.01, US 08.04.01|
|Notes||
|Open Issues||
|Test Cases|[Accepting Tests](https://github.com/CMPUT301F16T12/CloudyCar/blob/master/CloudyCar/app/src/test/java/com/cloudycrew/cloudycar/AcceptingTests.java)|

|UC 05.02.01||
|---|---|
|Use Case Name|Listing of accepted requests|
|Participating Actors|Driver|
|Goal|To display the driver information on requests they have accepted but have not begun or completed|
|Trigger|Driver opens the list of accepted requests|
|Precondition|Driver has accepted a request which is still awaiting confirmation|
|Postcondition|Driver sees a list of accepted requests awaiting confirmation|
|Basic Flow|1. Driver asks the system for the list of accepted requests|
||2. The system shows the driver the list of their accepted requests|
|Exceptions|2. Driver has no accepted requests which are awaiting confirmation|
||2.1 The system shows an empty list|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 05.01.01, US 05.02.01|
|Notes||
|Open Issues||
|Test Cases|[Accepting Tests](https://github.com/CMPUT301F16T12/CloudyCar/blob/master/CloudyCar/app/src/test/java/com/cloudycrew/cloudycar/AcceptingTests.java)|

|UC 05.03.01||
|---|---|
|Use Case Name|Visible acceptance|
|Participating Actors|Driver (primary) rider (secondary)|
|Goal|To let the driver see when his accepted offer is confirmed by a rider|
|Trigger|A rider confirms a driver's accepted request|
|Precondition|A driver has accepted a request|
|Postcondition|The driver can see that his accepted request was confirmed|
|Basic Flow|1. A driver accepts a request|
||2. A rider confirms that driver for the request|
||3. The system gives the driver visual feedback that the request was confirmed|
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.05.01, US 01.07.01, US 05.03.01, US 05.04.01|
|Notes||
|Open Issues||
|Test Cases|1.|

|UC 05.04.01||
|---|---|
|Use Case Name|Ride offer acceptance notification|
|Participating Actors|Driver (primary) rider (secondary)|
|Goal|To give the driver real time notification of confirmed requests, even if he is outside of the app|
|Trigger|A rider confirms a driver's accepted request|
|Precondition|The driver has accepted a request|
|Postcondition|The driver now has an e-mail notifying him of the confirmed request and a visible notification in app|
|Basic Flow|1. A driver accepts a request|
||2. A rider confirms that driver|
||3. The driver is sent an e-mail to notify him of the confirmed request|
||4. The system displays a notification inside of the app|
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.05.01, US 01.07.01, US 05.03.01, US 05.04.01|
|Notes||
|Open Issues||
|Test Cases|1.|