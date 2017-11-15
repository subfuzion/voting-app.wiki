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

## Prerequisites

* Docker version 17+
* A clone of [this repo](https://github.com/subfuzion/docker-ucdavis-coursera) on your system.

## Tasks

1. Create a network for the application services.
   * The network must be an `overlay` network.
   * The network name must be `votenet`.

1. Start the assessor service. The docker image is: `subfuzion/assessor`.
   * The service must use the `votenet` network. If the overlay network `votenet` does not exist,
     the service will not be able to be started. If the service is started without specifying
     the `votenet` network, the assessor will report the failure and exit.

1. Start the **database** service. The docker image is: `mongo:3.4`.
  * The service must be named `database`.
  * The service must use the `votenet` network.

1. Start the **queue** service. The docker image is: `redis:3.2`.
   * The service must be named `queue`.
   * The service must use the `votenet` network.

1. Start the **worker** service.
   * Build the `worker` image from the repo subdirectory: `src/worker`.
   * The image must be named `worker`.
   * The service must be named `worker`.
   * The service must use the `votenet` network.
   * The service should be started with `2` replicas.

1. Start the **vote** service.
   * Build the `vote` image from the repo subdirectory: `src/vote`.
   * The image must be named `vote`.
   * The service must be named `vote`.
   * The service must use the `votenet` network.
   * The service must publish port `5000` on the local host mapped to internal port `3000`.

1. Run the **voter** app in a container. The docker image is: `subfuzion/voter`.
   * The voter app must be run in an interactive terminal session.
   * Ensure the container will be automatically removed when the container exits.
   * The environment variable `PORT=5000` must be set for the container.
   * Enter a vote (it doesn't matter what you choose).
   * Get the vote results.

1. Scale the worker service.
   * Increase the replicas from `2` to `3`.

1. Add the log tasks.

1. Stop the `voter` container.

## What is assessed?

Core competencies:
* network management
* service configuration
* service management
* service monitoring

Specific tasks:

* Pull public images from Docker Hub.
* Build images from source.
* Create overlay network for application services.
* Start services attached to specific overlay network.
* Start services with specific port mappings.
* Configure environment variable settings to customize service operation.
* Scale a service.
* Start containers in an interactive terminal session and ensure automatic cleanup.
* View service logs.
* Restart services.
* Stop services.
