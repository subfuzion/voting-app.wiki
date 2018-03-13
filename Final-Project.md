The final project will utilize the skills you have acquired during this course with
a practical application. The project consists of a number of services that must
be configured and deployed as part of the voting application. While the voting
application appears simple, success with this project is a good reflection of your
ability to handle fairly sophisticated, real-world devops tasks using Docker.

## Assessor

The `assessor` will be used for evaluating the performance of the Voting App
running under Docker as part of course verification

The assessor is an additional service in this project. It must be started in order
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
* Create a network for application services.
* Start services attached to specific overlay network.
* Start services with specific port mappings.
* Configure environment variable settings to customize service operation.
* Scale a service.
* Start containers in an interactive terminal session and ensure automatic cleanup.
* View service logs.
* Restart services.
* Stop services.

## How the assessor works

The assessor will evaluate performance primarily by monitoring
the logs of each service for patterns that must be matched to indicate success.
Once implemented, the assessor will produce a report when it completes an
evaluation or when the evaluation times out. 
