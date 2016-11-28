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
||4. Driver is shown a list of open requests matching the geo-location filter|
|Exceptions|3. There are no open requests which match the geo-location filter|
||3.1 System displays an empty list and continues|
|Related Artifacts|US 01.01.01, US 04.01.01, US 10.02.01|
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
||4. Driver is shown a list of open requests matching the keyword filter|
|Exceptions|3. There are no open requests which match the keyword filter|
||3.1 System displays an empty list and continues|
|Related Artifacts|US 01.01.01, US 04.02.01|
|Test Cases|[Searching Tests](https://github.com/CMPUT301F16T12/CloudyCar/blob/master/CloudyCar/app/src/test/java/com/cloudycrew/cloudycar/SearchingTests.java)|

|UC 04.03.01||
|---|---|
|Use Case Name|Drivers can filter requests by price|
|Participating Actors|Driver|
|Goal|Allow a driver to search for open requests by price|
|Trigger|Driver applies a price filter to the list of open requests|
|Precondition|Driver wants to search for open requests by price|
|Postcondition|Driver is shown open requests that match the price filter|
|Basic Flow|1. Driver searches for open requests|
||2. Driver applies a price filter|
||3. System gets results that match the driver's price filter|
||4. Driver is shown a list of open requests matching the price filter|
|Exceptions|3. There are no open requests which match the price filter|
||3.1 System displays an empty list and continues|
|Related Artifacts|US 01.06.01, US 04.03.01|
|Test Cases|[Searching Tests](https://github.com/CMPUT301F16T12/CloudyCar/blob/master/CloudyCar/app/src/test/java/com/cloudycrew/cloudycar/SearchingTests.java)|

|UC 04.03.01||
|---|---|
|Use Case Name|Drivers can filter requests by price per kilometre|
|Participating Actors|Driver|
|Goal|Allow a driver to search for open requests by price per kilometre|
|Trigger|Driver applies a price per kilometre filter to the list of open requests|
|Precondition|Driver wants to search for open requests by price per kilometre|
|Postcondition|Driver is shown open requests that match the price per kilometre filter|
|Basic Flow|1. Driver searches for open requests|
||2. Driver applies a price per kilometre filter|
||3. System gets results that match the driver's price per kilometre filter|
||4. Driver is shown a list of open requests matching the price per kilometre filter|
|Exceptions|3. There are no open requests which match the price per kilometre filter|
||3.1 System displays an empty list and continues|
|Related Artifacts|US 01.06.01, US 04.04.01|
|Test Cases|[Searching Tests](https://github.com/CMPUT301F16T12/CloudyCar/blob/master/CloudyCar/app/src/test/java/com/cloudycrew/cloudycar/SearchingTests.java)|

|UC 04.05.01||
|---|---|
|Use Case Name|Addresses are visible to the driver while searching|
|Participating Actors|Driver|
|Goal|Allow a driver to see addresses pertinent to requests|
|Trigger|Driver searches for requests to accept|
|Precondition|Driver wants to search for open requests|
|Postcondition|Driver is shown open requests including their addresses|
|Basic Flow|1. Driver searches for open requests|
||2. System gets results that match the drivers keyword filter|
||3. Driver is able to see the addresses of the requests returned|
|Exceptions|3. There are no open requests|
||3.1 System displays an empty list and continues|
|Related Artifacts|US 01.01.01, US 04.04.01|
|Test Cases|[Searching Tests](https://github.com/CMPUT301F16T12/CloudyCar/blob/master/CloudyCar/app/src/test/java/com/cloudycrew/cloudycar/SearchingTests.java)|

|UC 04.06.01||
|---|---|
|Use Case Name|Browse and search for open requests by address|
|Participating Actors|Driver|
|Goal|Allow a driver to search for open requests by address|
|Trigger|Driver applies a address filter to the list of open requests|
|Precondition|Driver wants to search for open requests by address|
|Postcondition|Driver is shown open requests that match the address filter|
|Basic Flow|1. Driver searches for open requests|
||2. Driver applies a address filter|
||3. System gets results that match the drivers address filter|
||4. Driver is shown a list of open requests matching the address filter|
|Exceptions|3. There are no open requests which match the address filter|
||3.1 System displays an empty list and continues|
|Related Artifacts|US 01.01.01, US 04.05.01, US 04.04.01|
|Test Cases|[Searching Tests](https://github.com/CMPUT301F16T12/CloudyCar/blob/master/CloudyCar/app/src/test/java/com/cloudycrew/cloudycar/SearchingTests.java)|