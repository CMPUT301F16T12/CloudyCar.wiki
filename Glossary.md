#General Terminology
- **User Account**: All information about related to a user. See https://en.wikipedia.org/wiki/User_(computing)#User_account
- **User**: A person who has installed the app and created a Profile. See https://en.wikipedia.org/wiki/User_(computing)#End_user
- **Rider**: A user engaged in the process of requesting or receiving a ride.
- **Driver**: An user engaged in the process of accepting a ride request or giving a ride.
- **Route**: The path of travel requested by a Rider, which includes a "start" and "end" location.
- **Request**: The broadest representation of what a Rider creates when they use the app, including but not limited to information about the requested Route, users involved, and suggested price.

#Stages of a Request
1. **Pending**: The user has successfully posted the ride request.
2. **Accepted**: A driver has accepted the posted ride request.
3. **Confirmed**: The user has confirmed they are happy with the driver, and would like to start the ride.
4. **Completed**: The ride has concluded and both parties are ready to handle payment.

#Driver-related Terminology
- **Geo-filtered requests**: The list of Pending Requests presented to a Driver after they have set a Pickup and/or Drop-off Region.
- **Keyword-filtered requests**: The list of Pending Requests presented to a Driver after they have entered a Keyword into the keyword filter field.
- **Keyword**: A String entered by a Driver into the keyword filter field. See https://en.wikipedia.org/wiki/Index_term
- **Pickup Region**: The circular, Driver defined area that all geo-filtered Request's Routes must have their start location within.
- **Drop-off Region**: The circular, Driver defined area that all geo-filtered Request's Routes must have their end location within.

#Rider-related Terminology
- **Suggested Price**: The price recommended by the app for a given Request 

#Technical Terminology
- **Local Data**: All data accessible by a user within the app without internet connectivity.
- **Username**: The unique identifying name associated with a profile.

#Reference Links
- Our app facilitates peer to peer transactions. See https://en.wikipedia.org/wiki/Sharing_economy and https://en.wikipedia.org/wiki/Uberisation
- Our app will make use of Google Maps API's to display Route information. See https://developers.google.com/maps/
- Our app allows Riders to post offers to be accepted by Drivers, enabling them to set their own price. This is similar to how Kijiji works, except with rides instead of services. See http://www.kijiji.ca/.









