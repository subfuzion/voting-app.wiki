Welcome to the course wiki!

## Final Project

The final project will utilize the skills you have acquired during this course with
a practical application. The project consists of a number of services that must
be configured and deployed as part of a voting application. While the voting
application appears simple, success with this project is a good reflection of your
ability to handle fairly sophisticated, real-world devops tasks using Docker.

### Application Architecture

![Voting app architecture](https://raw.githubusercontent.com/subfuzion/docker-ucdavis-coursera/master/images/voting-app-architecture.png)

The application consists of the following:

 * Voter - this is the client application that users use to cast votes.
 * Vote - this is the service that provides a REST API for casting votes and
   retrieving vote tallies. The `voter` application is the client that uses
   this API. When a vote is posted to the API, the service pushes it to a queue
   for subsequent, asynchronous processing. When a request is made for vote
   results, the service submits a query to a database where votes are ultimately
   stored by a worker processing the queue.
 * Worker - this is a background service that watches a queue for votes and stores
   them in a database. The worker represents a typical service component designed
   to scale as needed to handle various asynchronous processing tasks, typically pulled from a queue,
   so that the main service doesn't get bogged down handling requests.
 * Queue - this is a service that allows the vote service to post votes without
   slowing down to do any special processing or waiting for a database to save
   votes. The queue is an in-memory data store (using Redis) that enhances performance
   by not requiring the vote service to wait on the database since database operations
   that involve disk I/O are much slower; consequently, the vote service is ready
   to continue to accept new API requests faster. Redis (and similar tools) are
   typical components of many real-world applications that require message queue,
   publish-subscribe, key-value storage, or caching support.
 * Database - this service (using MongoDB) provides structured data storage and query
   support. One or more types of database are typical service components of most
   real world applications.

### Assessor

The assessor is an additional service of this project. It must be started in order
to monitor and evaluate the performance of the application and assess success in
achieving various tasks.

The assessor will watch for various events to occur, such as the creation of
various overlay networks and services. It will monitor both Docker events as
well as the logs of the individual services to track progress and the successful
accomplishment of various tasks.

The assessor will produce a report and then stop once it has observed that all
tasks have completed or else once a specific amount of time
has elapsed. The report will indicate all the tasks that were successfully
completed within the allotted time. The report will be displayed to the user and
will also be posted to URL that is used for tracking status.

