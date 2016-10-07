For US 01.01.01: 
Use Case 01.01.01: Request rides between two points 
* Test 1: able to construct a Request obj - check has related methods 
* Test 2: specify point A and point B - return false/exception if A or B is missing 
* Test 3: request rides - cannot request if you are a driver or if invalid contact info

For US 01.02.01:
Use Case 01.02.01: Show current requests 
* Test 1: a valid "pending" request features [{route}, {Contact Info}, price]
* Test 2: list featuring valid requests - empty if no requests, scrollable if too many requests

For US 01.03.01: 
Use Case 01.03.01: Accept requests 
* Test 1: select a request to accept - indication that a request has been changed to "accepted" 

For US 01.04.01: 
Use Case 01.04.01: Cancel requests 
* Test 1: remove request from current-requests list - cancellation should be reflected in driver's list as well

For US 01.05.01: 
Use Case 01.05.01: Phone/Email driver 
* Test 1: display driver info - construct intent with driver's info

For US 01.06.01: 
Use Case 01.06.01: Estimate fair fare 
* Test 1: Compute fare - return calculation based on point A and point B

For US 01.07.01: Confirm completion of a request and enable payment
Use Case 01.07.01: 
* Test 1: 

For US 01.08.01: Confirm driver
Use Case 01.08.01: 
* Test 1: 

For US 02.01.01: 
Use Case 02.01.01: View status of request
* Test 1: return request's type and related information 

For 03.01.01: 
Use Case 03.01.01: User profile creation 
* Test 1: can construct user object
* Test 3: edit user object -> "get" user info with new changes

For 03.02.01: 
Use Case 03.02.01: Edit profile information
* Test 1: queries server for uniqueness of username

For 03.03.01: 
Use Case 03.03.01: Retrieve user
* Test 1: return User object using username