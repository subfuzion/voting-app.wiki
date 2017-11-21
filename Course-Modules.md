The course is divided into modules described here. Each of these modules builds
on the skills acquired working with the Voting App. The last module presents the
final project. Completion of the final project demonstrates successful achievement
of the skills taught and objectives stated for this introductory course to Docker.

## Contents

[Module 1](#Module-1)

[Module 2](#Module-2)

[Module 3](#Module-3)

[Module 4](#Module-4)


## [[Module 1]]

#### Overview

In this module we will introduce Docker and discuss a bit of its history and
the benefits it offers modern developers.

Next we will introduce the application and the individual services that compose
it that will be used during the course for becoming acquainted with Docker.

We will then dive into running containers for background services. We will
leverage two popular services used to provide data storage support for many
applications ([Redis](https://redis.io/) and [MongoDB](https://www.mongodb.com/))
and cover the basics of starting, inspecting, monitoring, stopping and removing
containers.

#### Objectives:

 * Demonstrate a basic understanding of the history and benefits of Docker.
 * Identify the types of problems that Docker can help with.
 * Start, stop, and remove containers that run in the background.
 * Check status and resource usage metrics of a running container.
 * View the logs of a running container.
 * Run a command inside a running container.

#### Details

See [[here | Module 1]].


## [[Module 2]]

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
 * Manually test containers and monitor logs to verify performance.
 * Run automated tests that verify correct configuration and performance.
 * Publish and map ports to the container's host.
 * Start, stop, and remove an interactive container connected to a terminal.

#### Details

See [[here | Module 2]].


## [[Module 3]]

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

#### Details

See [[here | Module 3]].


## [[Module 4]]

#### Overview

In this final module, we summarize the skills taught in this course, review the Voting App
architecture, discuss the tasks that will be involved in completing the final project, and
discuss troubleshooting strategies.

#### Objectives:

 * Complete the [[Final Project]].

#### Details

See [[here | Module 4]].

