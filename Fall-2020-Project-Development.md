# Summary
This document covers details on how the uMigrate project will be improved over the Fall 2020 Term.

## Video Calls (Website and Mobile)
In order to improve communication between users, we want to add the ability for users to have video calls on the mobile app and website. We can use a technology called WebRTC (Real Time Communication) to implement live video chats between 2 or more clients. Our end-goal is to have built-in support for video chats on the messaging page for both the mobile app and website. More information on how to use WebRTC can be found at https://webrtc.org/.

## Maps Integration (Website and Mobile)
Whenever a user views an event post that has a specific location, we want to show a map view of the location so it is easier for the user to know how to get there. Additionally, we want to have a built-in navigation using the client's location to give real-time directions on how to get to the event location. Similarly, for housing listings, we want to show a map view of the location where the housing is located. For possible map APIs that we can use, check out https://nordicapis.com/5-powerful-alternatives-to-google-maps-api/.

## Validating addresses (API)
Whenever a user is sending an addressing in a POST request, we need to validate that the address is correct to keep all addresses stored in the database as valid. This will include checking that the combination of the street number, street, city, division, and country do exist. We can do this by using a map API and checking if it can find the address specified in the POST request. For information on possible map APIs, check out https://nordicapis.com/5-powerful-alternatives-to-google-maps-api/.

## LinkedIn Integration (Mobile and Website)
Users should be able to connect their LinkedIn account to their uMigrate account in order to improve the professional networking experience that uMigrate has to offer. We can use the LinkedIn API to allow users to connect with other users on LinkedIn all through the uMigrate website or mobile app. We will need a page dedicated for signing in and setting up LinkedIn integration. For more information on how to use the LinkedIn API, please check out https://developer.linkedin.com/docs/rest-api.

## Viewing previous employment (Mobile, Website, and API)
In order to improve professional networking on uMigrate, we should give users the ability to show the places they have worked at before. This will help people find who to talk to when applying to certain jobs so they can ask questions and talk about the job.

## Reporting (Mobile, Website, API,and  Cloud-Ops)
Users should be able to report other users who are making unacceptable posts or comments through the website or mobile app. When reporting a user, an email should be sent to the support team's email for them to deal with the issue. When designing the reporting feature, the API must have endpoints for creating and retrieving report objects located in the database. Report objects can be deleted only by a member of the support team.

## Monitoring, Logging, and Metrics (API, Cloud-Ops)
In order to keep the health of the uMigrate infrastructure in top shape, we need to ensure that it is running well at all times. Specifically, this means monitoring the CPU and networking usage of the uMigrate server, finding how many requests are being made to the server, identifying when the server is down so we can respond promptly, and API error logging. We will be using a tool called Sentry for creating dashboards for us to use to monitor the performance metrics and logs of the server. For information on how to use Sentry, check out https://sentry.io/welcome/. For more information on logging with Django, check out https://docs.djangoproject.com/en/3.0/topics/logging/#configuring-logging and https://docs.djangoproject.com/en/3.0/ref/contrib/messages/#message-level.

## Administrative Page (API, Cloud-Ops)
We need to create a page only for uMigrate administrators to perform administrative tasks like clearing and modifying existing resources. This will help the customer support team deal with any issues with a user's profile or posts they've made. Also, some scheduled tasks such as clearing old posts should be configurable on this page. We will need to create custom tasks for executing these administrative tasks that may require writing SQL scripts.

## Database Back-up and snapshots (Cloud-Ops)
In order to preserve the database stored in the event of a server deallocation, we need to create snapshots of the database for a newly allocated server so we can restore the data. For information on how to create database back-ups on PostgreSQL, check out https://www.postgresql.org/docs/9.1/backup.html.

## Blue Green Deployment (Cloud-Ops)
In order to minimize the amount of downtime for the users whenever we are deploying an update to the server configuration, we want to implement blue-green deployment. This means that if we need to update the server, we can create a new server, configure it, transfer data from the database to the new server, and then switch the network traffic onto the new server. The original server can then be deallocated or used for development. For information on blue-green deployment, check out https://www.sumologic.com/glossary/blue-green-deployment/.

## Security Policy on GitHub (cloud-Ops)
We should write up a security policy on GitHub for clear instructions on how users should report security vulnerability to the support team. For more information on writing security policies on github, checkout https://help.github.com/en/github/managing-security-vulnerabilities/adding-a-security-policy-to-your-repository.