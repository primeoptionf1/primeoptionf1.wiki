#High Level Requirements

###Front End Requirements
* As a user I want to access the system from a web browser so that I can access the application from a laptop.
* As a user I want to access the system from a mobile web browser so that I can access the application from a mobile device without installing a standalone app.
* As a user I want to access the system using an Android app that I can access the application from a mobile device without using a browser.
* As a user I want to access the system using an iOS app that I can access the application from a mobile device without using a browser.

###Authentication Requirements
* As a user I want to log in using my Google account so that I can access my account.
* As a user I want to be denied access to my account if my credentials aren't correct, so that other people cannot access my account.

###Prediction Requirements
* As a user I want to make a prediction of the finishing position of a driver of a future race so that I can earn points.
* As a user I want to make a prediction of the finishing position of a constructor of a future race so that I can earn points.
* As a user I want to view previous predictions so that I am aware of my past activity.
* As a user I want to retrieve the results of previous predictions so that I obtain points.

###Fantasy Team Requirements
* As a user I want to view my budget so that I can create a team of two drivers that I can afford.
* As a user I want to create a team of two drivers that I can afford so that I can view their results in future races.
* As a user I want to be notified that I cannot afford a team if they aren't within my budget that I can select different drivers for my team.
* As a user I want to view my team of two drivers so that I am aware of my past activity.
* As a user I want to change a driver in my team so that I can obtain their results of future races.
* As a user I want to view the results of my team this season so that I can obtain points.

### F1 Data Requirements
* As a user I want to see a list of this seasons drivers and their salaries so that I can create a team and make predictions.
* As a user I want to see a list of this seasons constructors so that I can make predictions.
* As a user I want to see the race schedule so that I can make predictions for specific races.
* As a user I want to see the results for a given race so that I can make predictions for future races and change my team.

### Technical Requirements
* As a developer I want to create the web front end using the Django framework so that I gain experience of the framework.
* As a developer I want to create a mobile compatible web front end so that I can access the system using a mobile browser.
* As a developer I want to create a mobile app using PhoneGap so that I can access the app across multiple operating systems.
* As a developer I want to create a public web service to be used by the front end applications so that the downstream services are shared regardless of front end platform.
* As a developer I want to use an API Management system so that API Keys, Rate limiting and stubs can be implemented.
* As a developer I want to use a third party web service to obtain Formula 1 data so that I can implement the Fantasy F1 game logic. 
* As a developer I want to access the third party web service through an API proxy so that rate limiting can be implemented to ensure the application meets the Reasonable use policy. 
* As a developer I want to develop a number of Java microservices using Camel and CXF so that I can implement the Fantasy F1 game logic and gain experience with these technologies.
* As a developer I want to host the services on AWS so that I gain experience with scalable cloud hosting solutions.
* As a developer I want to performance test the system so that I can understand the AWS configuration for scaling.
* As a developer I want to use DynamoDB when persisting data so that I gain experience with schema-less storage.
* As a developer I want to implement database caching to reduce the number of calls to the database under load.
* As a developer I want to encrypt some data using a key stored in an Amazon S3 bucket so that I gain experience using this technology.
* As a developer I want to security communication between downstream web services using mutual SSL.
* As a developer I want to develop unit, integration, automation and performances tests to ensure the quality of the system.