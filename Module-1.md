In this module we provide a brief background on Docker and explain its benefits and the
types of problem it is intended to solve.

Then we will demonstrate and discuss various operations on containers
using two common open source projects for data storage, Redis and Mongo.

## Contents

[Objectives](#objectives)

[Tasks](#tasks)

[Assessment](#assessment)

## Objectives

See [[Module 1 Objectives| Course-Modules#module-1]].

## Discussion Topics

Discussion prompts for student group chat:

 * What kind of need to students see for Docker in their own environment.

## Tasks

#### Start a Redis container as a background service.

Run in detached (`-d` | `--detach` | `-d=true`) mode. Name the container `queue`.

    $ docker run -d --name=queue redis

#### View logs for the queue container

    $ docker logs queue

##### Show how to follow ("tail") the logs

Open another terminal and leave the following command running.

    $ docker logs -f queue

Enter `ctrl-c` in the terminal to exit the command.

#### View stats for the queue container

    $ docker stats queue

#### Inspect Docker details about the container

    $ docker inspect queue

#### Run a command inside the running container

You can run commands in the running command:

    $ docker exec -t queue ls

    $ docker exec -i -t queue redis-cli

Mention that short flags like `-i` and `-t` can be combined: `-it`.

You can even run the command to start a shell session inside the container:

    $ docker exec -it queue sh

Either of the above techniques can be used to manually inspect, test, and
diagnose a container.

#### Reinforce the skills using a Mongo database container.

    $ docker run -d --name=database mongo

#### List the running containers on the system

    $ docker ps
    $ docker container ls

#### Stop the containers

    $ docker stop queue
    $ docker stop database

#### Explain difference between stopped and removed

    $ docker container ls -a

#### Show how to remove the containers

    $ docker rm queue
    $ docker rm database

#### Show how to stop and remove containers in one step

    $ docker rm -f <container>

#### Show how to kill a container

    $ docker kill <container>

##### Discuss signals and how the kill command actually works

    $ docker kill -s KILL <container>

Discuss issues regarding why the container process might not actually be able
to receive signals. See [here](https://docs.docker.com/engine/reference/commandline/kill/#extended-description).

## Assessment

#### Demonstrate a basic understanding of the history and benefits of Docker
* What are some of the foundational technologies that Docker is based on?
  - [ ] FreeBSD jails
  - [ ] chroot
  - [ ] cgroups
  - [ ] namespaces
  - [ ] LXC
  - [ ] All of the above

* Why is isolation important?
  - [ ] Security
  - [ ] Protection against corruption
  - [ ] Performance
  - [ ] Both a and b

#### Identify the types of problems that Docker can help with
* 
  - [ ] Repeatable deployments
  - [ ] Host independence
  - [ ] Distribution
  - [ ] All of the above


#### Start, stop, and remove containers that run in the background
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 


#### Check a running container's status and resource usage metrics
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 


#### View the logs of a running container
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 


#### Run a command inside a running container
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 

