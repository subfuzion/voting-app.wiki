## Overview

This page describes how to start the Voting App manually. This is not the
generally preferred way to start an application that comprises a number of
services, but nevertheless, it is useful to learn how to start service
containers individually, attach them to the same network, and then access
them.

### Create a bridge network

Create a bridge network that will be shared by the services so they can communicate
with each other while being isolated from the host.

    $ docker network create -d bridge bridgenet

### Start a MongoDB container

MongoDB is a NoSQL database that we will use for storing votes. We will use the
official image from Docker Hub:

    $ docker run -d --network bridgenet --name database mongo:3.6

### Start a Redis container

Redis provides a fast in-memory data store that we will use as a queue. Votes will
be pushed to the queue, where workers will dequeue them asynchronously for saving
to the MongoDB database for subsquent query processing.

Like, MongoDB, there is already an official image that we can use:

    $ docker run -d --network bridgenet --name queue redis:3.2

### Start a Vote Worker container

A vote worker pulls votes from the queue and saves them to the database for
subsequent query processing.

If you want to build the worker image from source:

    # from the root of the repo
    $ cd src/worker
    $ docker build -t worker .

Then you can start it:

    $ docker run -d --network=bridgenet --name=worker worker

Or, if you want to skip building and use the image already on Docker Hub:

    $ docker run -d --network=bridgenet --name=worker subfuzion/vote-worker

    
### Start a Vote API container 

The `vote` service provides the API that clients will use to submit votes and fetch
voting tally results. The vote service receives votes that it then pushes to the
queue (where they will subsequently pulled by workers and saved to the database),
and it also queries the database to tally the votes. 

If you want to build the vote image from source:

    # from the root of the repo
    $ cd src/vote
    $ docker build -t vote .

Then you can start it:

    $ docker run -d --network=bridgenet --name=vote vote

Or, if you want to skip building and use the image already on Docker Hub:

    $ docker run -d --network=bridgenet -p 3000:3000 --name=vote subfuzion/vote-vote

### Run the voter client in container

The `voter` app is a command-line application (CLI) that you run to cast votes and query
voting results.

Open another terminal for the following steps.

If you want to build the voter image from source:

    # from the root of the repo
    $ cd src/voter
    $ docker build -t voter .

Then you can start it:

    $ docker run -it --rm --network host --name voter voter CMD

Or, if you want to skip building and use the image already on Docker Hub:

    $ docker run -it --rm --network host --name voter subfuzion/voter CMD

where `CMD` is either `vote` or `results`.

## Cleaning up

    $ docker rm -f voter vote worker queue database
    
