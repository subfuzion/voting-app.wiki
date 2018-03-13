The Voting App will be used during the introductory course to become
acquainted with Docker. The course is divided into modules described
in [[Course Modules]].

Recipes will be provided for deploying the Voting App into various public
cloud environments. The first cloud recipe shows how to deploy to
[[AWS ECS using Fargate | Deploy the Docker Voting App to AWS ECS with Fargate]].

## Application Architecture

![Voting app architecture](https://raw.githubusercontent.com/subfuzion/docker-ucdavis-coursera/master/images/voting-app-arch-1.png)

The application consists of the following:

* **Vote Client** - (`voter`) the command-line application used to cast votes and query voting results.
* **Vote API** - (`vote`) the service that provides a REST API for casting votes and
   retrieving vote tallies. The `voter` application is the client that uses
   this API. When a vote is posted to the API, the service pushes it to a queue
   for subsequent, asynchronous processing. When a request is made for vote
   results, the service submits a query to a database where votes are ultimately
   stored by a worker processing the queue.
* **Worker** - a background service that watches a queue for votes and stores
   them in a database. The worker represents a typical service component designed
   to scale as needed to handle various asynchronous processing tasks, typically pulled from a queue,
   so that the main service doesn't get bogged down handling requests.
* **Queue** - the message queue service that allows the vote api service to post votes without
   slowing down to do any special processing or waiting for a database to save
   votes. The queue is an in-memory data store (using Redis) that enhances performance
   by not requiring the vote service to wait on the database since database operations
   that involve disk I/O are much slower; consequently, the vote service is ready
   to continue to accept new API requests faster. Redis (and similar tools) are
   typical components of many real-world applications that require message queue,
   publish-subscribe, key-value storage, or caching support.
* **Database** - the database service (using MongoDB) for structured data storage and query
   support. One or more types of database are typical service components of most
   real world applications.

### Goals

The goal is to provide a demonstration and orientation to Docker, covering a
range of concepts and tasks for building, deploying and monitoring an application.

Orchestration concepts and tasks will also be showcased here, including the use of
[Docker Swarm mode](https://docs.docker.com/engine/swarm/) and
[Kubernetes](https://kubernetes.io/).

Real world production concerns, such as monitoring, rolling updates, etc., will also be introduced.

Finally, the application will be used to demonstrate evolving Cloud-native concepts,
such as service meshes.

## Introduction to Docker Course

The app will be used for an introductory course called **Software Containerization
with Docker for Developers**.

The course will be offered through the [UC Davis Extension](https://extension.ucdavis.edu/online-learning) online program, available on [Coursera](https://www.coursera.org/) sometime in spring of 2018.

See the [wiki](https://github.com/subfuzion/docker-voting-app-nodejs/wiki) for more
detail about course modules.

### Rationale for this implementation

The original app is a great demonstration of how Docker can be used to containerize
any process of a modern polyglot application, regardless of the programming language
used and runtime environment needed for each one. From a devops perspective, this is
a compelling example of Docker's benefits.

However, if you are a developer who is also interested in hacking on the application
a bit to experiment with it as well as to extend your knowledge around Docker, then
the use of so many different languages can pose a slight barrier. This version of the
app has been developed to support an introductory course on Docker and is meant to be
slighly easier to hack on for just that reason.

It's hard to pick a single language that will please everyone. The decision was made
to settle on [Node.js](https://nodejs.org/) due to its popularity for API development and because of the number of programmers who have had some exposure to [JavaScript](https://www.javascript.com/).

While JavaScript has its quirks, the code for the various packages in this example
are written using the latest EcmaScript support that is available in LTS (`8.0+`) and
later versions of Node (See [node.green](http://node.green/)). In particular, the use
of [async functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) should make control flow somewhat easier to follow for developers not as familiar with Node asynchronous
callback conventions.

As modest as the app is in terms of actual functionality (it only supports casting
votes and querying the vote tally), it has nevertheless been designed to reflect principles of modern [12-Factor Apps](https://12factor.net/) well suited to showcasing Docker's benefits.
