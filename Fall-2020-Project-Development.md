# Summary
This document covers details on how the uMigrate project will be improved over the Fall 2020 Term. Each heading represents an epic to be undertaken by the team/teams mentioned in the parentheses. For any questions regarding these epics, ask the product design team.

## Build the Base Mobile App (Mobile)
Before any other development on the mobile app can occur, it needs to get caught up to speed with the current website. Any features that the website currently implements must also be implemented on the mobile app. This includes the community, housing, marketplace, settings, and messaging page. The UI design should follow the prototype on Framer. You can view the prototype by visiting https://framer.com/share/Mobile-App--7ao33zSd0mTqWRbLJYeU/j0Wd1tc7U.
* Highest priority

## Website UI Redesign implementation (Website)
Before any other development on the website can occur, we need to finish the base website and implement all the base features of umigrate. This includes finishing the community, housing, marketplace, settings, and messaging page. The UI design should follow the prototype on Framer.
* Highest priority

## Maps Integration (Mobile and Website)
Whenever a user views an event or housing post that has a specific location and clicks on the location button, we want to show a street view and satellite view of the exact location inside a pop-up modal. Additionally, we want to have a built-in navigator that uses the client's current location to give real-time directions on how to get to the location. For possible map APIs that we can use, check out https://nordicapis.com/5-powerful-alternatives-to-google-maps-api/.
* Low priority

## Viewing previous and current employment (Mobile and Website)
On a user profile, we should give users the ability to checkout and share the jobs they've worked at and/or are currently working at. Also, users should be able to search for other users based on job types.
* Medium priority

## Video Calls (Mobile and Website)
In order to improve communication between users, we want to add the ability for users to have video calls on the mobile app and website. We can use a technology called WebRTC (Real Time Communication) to implement live video chats between 2 or more clients. Our end-goal is to have built-in support for video chats on the messaging page for both the mobile app and website. Collaboration with the API team may be required in order to transfer information between users in order to start the video chat (most likely the public IP addresses). More information on how to use WebRTC can be found at https://webrtc.org/.
* Lowest priority; dependent on the 85% completion of the messaging page

## Reporting Users (Mobile, Website and API)
Users should be able to report other users who are making unacceptable posts or comments through the website or mobile app. Users can report another user through either the website or mobile app. When this happens, they will make an API call that will create a reporting object that has information on the reporter, the one being reported, and the reason for being reported, and save it in the database. These reporting objects can be accessed through the admin page.
* High priority; API must be done first before mobile/website

## LinkedIn Integration (Mobile, Website, and API)
Users should be able to add their LinkedIn profile link to their uMigrate profile. We need to verify that the link they provide does exist by using the LinkedIn API. For information on how to use the LinkedIn API, checkout https://developer.linkedin.com/docs/rest-api.
* Medium priority; API must be done first before mobile/website

## Validating addresses (Mobile, Website, and API)
Whenever the website or mobile app sends a POST request to create an event or housing post, we need to validate that the address provided is correct (If no address is provided, then we can skip it). This will include checking that the combination of the street number, street, city, division, and country do exist. Also, right before they press the create button, it will show them a street view and satellite view of the location specified. We can do this by using a map API and checking if it can find the address specified in the POST request. If the address is incorrect, we can return an error message in the response. For information on possible map APIs, check out https://nordicapis.com/5-powerful-alternatives-to-google-maps-api/.
* Low priority; API must be done first before mobile/website

## Administrative Page (API)
We need to override Django's built in Admin page so we can perform administrative tasks like clearing and modifying existing resources, viewing reported users, sending out emails to users, and more, all through the webpage. We will need to create custom views for executing these administrative tasks while keeping the current views from the Django Admin page. For more information on the Django Admin page, check out https://docs.djangoproject.com/en/3.1/ref/contrib/admin/.
* High priority; dependent on the Reporting Users epic

## Monitoring, Alerting, and Metrics (API, Cloud-Ops)
We need to ensure that all the web servers and applications on those servers are running well at all times. Specifically, this means monitoring the CPU and networking usage of the uMigrate server, finding how many requests are being made to the server, identifying when the server is down so we can respond promptly, and API error logging. We will be using a tool called Sentry for creating dashboards for us to use to monitor the performance metrics and logs of the server. We also need to set up alerts so that the team is notified whenever something is wrong (i.e. a server is not responding to http requests). For information on how to use Sentry, check out https://sentry.io/welcome/ and https://docs.sentry.io/platforms/python/guides/django/. For more information on logging with Django, check out https://docs.djangoproject.com/en/3.0/topics/logging/#configuring-logging and https://docs.djangoproject.com/en/3.0/ref/contrib/messages/#message-level.
* Medium priority; API must be done first before cloud-ops

## Database Back-Up (Cloud-Ops)
Whenver we are about to deallocate a VM instance, we need to create a database back-up file for the PSQL DB. The back-ups should also be executed automatically on a set schedule. Once a back-up is created, we need to send the back-up file to a simple storage service bucket (called a Storage Spaces on digital ocean) to keep the files safe. Once a new server is allocated, we need to take the latest back-up file from the storage space and restore the database onto the new server. For information on how to create database back-ups on PostgreSQL, check out https://www.postgresql.org/docs/9.1/backup.html and https://www.linode.com/docs/databases/postgresql/how-to-back-up-your-postgresql-database/. For more information on Spaces, check out https://www.digitalocean.com/products/spaces/.
* High priority

## Blue Green Deployment (Cloud-Ops)
In order to minimize the amount of downtime for the users whenever we are deploying an update to the server configuration, we want to implement blue-green deployment. This means that if we need to update the server, we can create a new server, configure it, transfer data from the database from the old server to the new server, and then using a load balancer, switch the network traffic onto the new server. The original server can then be deallocated or used for development. For information on blue-green deployment, check out https://www.sumologic.com/glossary/blue-green-deployment/. For more information on using load balancers on Digital ocean, check out https://www.digitalocean.com/products/load-balancer/.
* Medium priority; dependent on Database Back-Up epic

## Testing (Cloud-Ops)
Once code from the mobile app, website, or API has been merged to master, it needs to run through a series of tests to ensure the code works as intended. First will be unit tests and integration tests that are executed in the build pipelines for the website, mobile, and API. If these tests fail, then the pipeline will not create a build artifact to be released. Second will be system tests that are executed in a Visual Studio Test task in the release pipelines for the infrastructure. These tests will most likely use the Selenium web driver to simulate a user using the dev.umigrate.ca website. These tests will also be written in C# and the code for these tests will be in the /infrastructure folder of the umigrate repo. The system tests will be executed after the dev stage in the pipeline. For more information on selenium testing with C#, check out https://www.guru99.com/selenium-csharp-tutorial.html.
* High priority
