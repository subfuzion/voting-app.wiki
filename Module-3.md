In this module we cover a number of important concerns, such as

 * the ephemeral nature of containers and how to persist data so it is not lost between
   container restarts
   * discuss Docker volumes and bind-mounts and when and why to prefer one over the other
 * how to define and build custom images that tailor the runtime environment for
   services you need or want to share with others
 * how to publish your images to a common registry (Docker Hub)
 * how to use tags with images
 * how to use important image management commands

## Contents

[Objectives](#objectives)

[Tasks](#tasks)

[Assessment](#assessment)


## Objectives

See [[Module 3 Objectives| Course-Modules#module-3]].


## Discussion Topics

Discussion prompts for student group chat:

 * 


## Tasks

#### Create a bind mount

Explain the benefit and main use cases for a bind mount.

    $ docker run -v $PWD:/root alpine sh

#### Create a volume

Explain the advantage over a bind mount.

    $ docker run -v NAME:/path IMAGE CMD

#### Create a Dockerfile

Discuss some of the most important instructions for the file. Review the sample
Dockerfile files in the project.

#### Build an image from the Dockerfile

    $ docker build -t vote .

#### Publish an image to Docker Hub

Explain the requirements to be able to publish the Dockerfile

* proper name

#### List images on the host

    $ docker image ls

#### Remove images from the host

    $ docker image rm

## Assessment

#### Use volumes to store container data on the host so it persists between container restarts
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 


#### Build a custom image
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 


#### Apply tags to an image
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 


#### Use various image management commands to list, publish, and remove images
* 
  - [ ] 
  - [ ] 
  - [ ] 
  - [ ] 

