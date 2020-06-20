# Summary
This document covers details on how the uMigrate project will be improved over the Fall 2020 Term.

## Video Calls (Website and Mobile)
In order to improve communication between users, we want to add the ability for users to have video calls on the uMigrate mobile app and website. We can use a technology called WebRTC (Real Time Communication) to implement live video chats between 2 or more clients. More information on how to use WebRTC can be found at https://webrtc.org/.

## Coffee Talks
Dharini will fill this out

## Maps integration (Website and Mobile)
Whenever a user views an event post that has a specific location, we want to show a map view of the location so it is easier for the user to know how to get there. Additionally, we want to have a built-in navigation using the client's location data to give directions on how to get to the event location. Similarly, for housing listings, we want to show a map view of the location where the housing is located. While Google Maps API is a reputable tool, it is quite costly. For alternatives, check out https://nordicapis.com/5-powerful-alternatives-to-google-maps-api/.

## Validating addresses (API)
Whenever a user is sending an addressing in a POST request, we need to validate that the address is correct to keep all addresses stored in the database as valid. This will include checking that the combination of the street number, street, city, division, and country do exist. We can do this by using a map API and checking if it can find the address specified in the POST request. For information on possible map APIs, check out https://nordicapis.com/5-powerful-alternatives-to-google-maps-api/.

## Reporting (Mobile, Website, API, Cloud-Ops)
Users should be able to report other users who are making unacceptable posts or comments through the website or mobile app. When reporting a user, an email should be sent to the support team's email for them to deal with the issue. When designing the reporting feature, the API must have endpoints for creating and retrieving report objects located in the database. Report objects can be deleted only by a member of the support team.

## LinkedIn integration (Mobile and Website)
Users should be able to connect their LinkedIn account to their uMigrate account in order to improve the professional networking experience that uMigrate has to offer. We can use the LinkedIn API to allow users to connect with other users on LinkedIn all through the uMigrate website or mobile app. We will need a page dedicated for signing in and setting up LinkedIn integration. For more information on how to use the LinkedIn API, please check out https://developer.linkedin.com/docs/rest-api.

