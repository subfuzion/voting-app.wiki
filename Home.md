## Modules

### [[Module 1]]

#### Overview

In this module we will dive right into running containers for background services.
We will use two popular services used to provide data storage support for many
applications: [Redis](https://redis.io/) and [MongoDB](https://www.mongodb.com/).

We will cover the basics of starting, inspecting, monitoring, stopping and removing
containers.

#### Objectives:

 * Start, stop, and remove containers that run in the background.
 * Check a running container's status and resource usage metrics.
 * View the logs of a running container.
 * Run a command inside a running container.

### [[Module 2]]

#### Overview

In this module we introduce two other types of services:

One is intended to run as a background worker in a container. This worker
will access the other two containers to do some processing. For this application,
the worker reads messages from the Redis container serving as an application message
queue and writes them to the Mongo container serving as the database.

The other type of service is intended to run as the public API for the application.
It is the frontend service that applications clients will connect to cast votes and
query voting results.

In this module we will also introduce Docker networking so that the new services can
communicate with the others. We will also discuss publishing ports to the host as a
convenient way of accessing an individual service without setting up a network in
simple scenarios.

Finally, we will introduce running an interactive container connected to the terminal
so a user communicate with it through stdin and stdout. This container will be used to
run the client application that will connect to the API service.

#### Objectives:

 * Create a user-defined bridge network so that containers on the same host can communicate.
 * Start containers using the user-defined network.
 * Push data to the message queue container and monitor all container logs to verify
   configuration and performance.
 * Run automated tests that verify correct configuration and performance.
 * Publish and map ports to the container's host.
 * Start, stop, and remove an interactive container connected to a terminal.

### [[Module 3]]

#### Overview

In this module we introduce Docker volumes for persisting data on a host so that the database does
not lose information between container restarts.

We then introduce the process of building custom images and then publishing them to Docker Hub. We
will discuss the Dockerfile format and cover important instructions that are available. We will also
cover image tags and image management commands.

#### Objectives:

 * Use volumes to store container data on the host so it persists between container restarts.
 * Build a custom image.
 * Apply tags to an image.
 * Use various image management commands to list, publish, and remove images.

### [[Module 4]]

#### Overview

#### Objectives:

 

