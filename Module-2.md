In this module we will start three other types of containers:

 * a worker container for processing the queue and storing votes to the database
 * a container for hosting the voting API that serves as the frontend to the application
 * a container for running the voting client application used to submit votes and query results
   from the voting API

We will discuss networking and demonstrate how to set up a user-defined `bridge` network
that will allow the containers to be able to communicate with each other.

We will reinforce knowledge about creating and using interactive containers (the client)
and background services, and also reinforce monitoring and testing skills.

We will introduce automated tests that can verify the application is configured correctly and
performs as expected.

## Contents

[Objectives](#objectives)

[Tasks](#tasks)

[Assessment](#assessment)


## Objectives

See [[Module 2 Objectives| Course-Modules#module-2]].


## Discussion Topics

Discussion prompts for student group chat:

 * 


## Tasks

#### Create a bridge network for container communication

    $ docker network create -d=bridge votebridge

Demonstrate a simple test for the network:

    $ docker run -d --network=votebridge --name=pinger subfuzion/pinger
    $ docker run -it --rm --network=votebridge alpine ping pinger
    $ docker rm -f pinger

#### Start the worker service

    $ docker run -d --name=worker --network=votebridge subfuzion/worker

Try some manual testing

 * open separate terminals and follow the logs for each of the containers
 * use the redis-cli of the running redis container (`queue`) to manually add votes

Run the worker's automated tests:

    $ docker exec -t worker npm test

#### Start the voting API service

    $ docker run -d --name=vote --network=votebridge subfuzion/vote

Demonstrate running `curl` commands to test the API
 * run the `curl` command in a container connected to the `votebridge` network
 * restart the container and publish its exposed port to the local host.
   * map the local host port `5000` to the container's exposed port `3000`
   * run the `curl` command from the local system. Point out that the problem with
     this approach it that it presumes the availability of a particular version
     of `curl` on the local system, which is why the first method is the optimal,
     preferred approach.

Reinforce the benefit of automated testing in devops and demonstrate running the voting API's
tests:

    $ docker exec -t vote npm test

#### Start the vote client

    $ docker run -it --rm --name=voter --network=votebridge subfuzion/voter

## Assessment

#### Create a user-defined bridge network so that containers on the same host can communicate
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 


#### Start containers using the user-defined network
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 


#### Manually test containers and monitor logs to verify performance
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 


#### Run automated tests that verify correct configuration and performance
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 


#### Publish and map ports to the container's host
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 


#### Start, stop, and remove an interactive container connected to a terminal
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 

