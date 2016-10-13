|UC 04.01.01||
|---|---|
|Use Case Name|Browse and search for open requests by geo-location|
|Participating Actors|Driver|
|Goal|Allow a driver to search for open requests by geo-location|
|Trigger|Driver applies a geo-location filter to the list of open requests|
|Precondition|Driver wants to search for open requests by geo-location|
|Postcondition|Driver is shown open requests that match the geo-location filter|
|Basic Flow|1. Driver searches for open requests|
||2. Driver applies a geo-location filter|
||3. System gets results that match the drivers geo-location filter|
||3. Driver is shown a list of open requests matching the geo-location filter|
|Exceptions|3. There are no open requests which match the geo-location filter|
||3.1 System displays an empty list and continues|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.01.01, US 04.01.01, US 10.02.01|
|Notes||
|Open Issues||
|Test Cases|[Searching Tests](https://github.com/CMPUT301F16T12/CloudyCar/blob/master/CloudyCar/app/src/test/java/com/cloudycrew/cloudycar/SearchingTests.java)|

|UC 04.02.01||
|---|---|
|Use Case Name|Browse and search for open requests by keyword|
|Participating Actors|Driver|
|Goal|Allow a driver to search for open requests by keyword|
|Trigger|Driver applies a keyword filter to the list of open requests|
|Precondition|Driver wants to search for open requests by keyword|
|Postcondition|Driver is shown open requests that match the keyword filter|
|Basic Flow|1. Driver searches for open requests|
||2. Driver applies a keyword filter|
||3. System gets results that match the drivers keyword filter|
||3. Driver is shown a list of open requests matching the keyword filter|
|Exceptions|3. There are no open requests which match the keyword filter|
||3.1 System displays an empty list and continues|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts|US 01.01.01, US 04.02.01|
|Notes||
|Open Issues||
|Test Cases|[Searching Tests](https://github.com/CMPUT301F16T12/CloudyCar/blob/master/CloudyCar/app/src/test/java/com/cloudycrew/cloudycar/SearchingTests.java)|