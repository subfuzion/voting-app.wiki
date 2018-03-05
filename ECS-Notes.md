AWS ECS DEMO

## Overview

This post walks through deploying the Node.js version of the classic Docker [Voting App] to
AWS ECS using Fargate, leveraging [AWS CloudFormation](https://aws.amazon.com/cloudformation)
templates from [Nathan Peck's blog series] thatdeploys a socket.io chat app.

The Voting App comprises several services, as shown in the following diagram:

![Voting App diagram](https://raw.githubusercontent.com/subfuzion/docker-ucdavis-coursera/master/images/voting-app-architecture.png)





## Mongo Atlas

Create a database.

https://www.mongodb.com/cloud/atlas/pricing

Select AWS us-east-1 (N. Virgina)

Click the "Get Started Free" button. On the next page, make sure "M0" for free tier is selected. Name the cluster `voteapp`.


## Create a repo for the app on AWS ECR

Go to the [ECS Repositories page](https://console.aws.amazon.com/ecs/home?region=us-east-1#/repositories).

If you don't have any repos yet, you will see the following. Click the "Get Started" button.

![ECR Get Started](https://raw.githubusercontent.com/subfuzion/docker-voting-app-nodejs/master/images/ecr-get-started.png)


At the Repositories page, click the "Create repository" button and create a new repo called `voteapp`. When finished, you should see something like the following:

![voteapp repo created](https://github.com/subfuzion/docker-voting-app-nodejs/blob/master/images/ecr-create-repo.png?raw=true)


## Get the ECR login for docker

As you can see from the previous image, steps 1 and 2 are required to ensure that you are logged into ECR. To make it easy to copy and paste, the steps are repeated below:

    $ aws ecr get-login --no-include-email --region us-east-1

This command prints the `docker login` command for you with your credentials for logging into ECR. Copy and paste, then press enter to log in.

    $ docker login -u AWS -p ...
    Login Succeeded

## Create the voteapp cluster

The following command will create the initial stack with the essential cluster resources (security groups, roles, http load balancer, etc.).

    $ aws cloudformation deploy --stack-name=voteapp --template-file=aws/cluster.yml --capabilities=CAPABILITY_IAM


## Build the app images and push to the `voteapp` repo.

Save the repo root in an environment variable for the next steps.

    $ VOTEAPP_ROOT=$PWD

### Build the worker service image

    $ cd $VOTEAPP_ROOT/src/worker
    $ docker build -t worker .
    $ docker tag worker 654814900965.dkr.ecr.us-east-1.amazonaws.com/worker
    $ docker push 654814900965.dkr.ecr.us-east-1.amazonaws.com/worker

### Build the voteapi service image

    $ cd $VOTEAPP_ROOT/src/vote
    $ docker build -t voteapi .
    $ docker tag voteapi 654814900965.dkr.ecr.us-east-1.amazonaws.com/voteapi
    $ docker push 654814900965.dkr.ecr.us-east-1.amazonaws.com/voteapi

## Deploy database stack

SKIP this step for now.

```
aws cloudformation deploy --stack-name mongo --template-file=aws/mongo.yml
```

## Deploy queue stack

```
aws cloudformation deploy --stack-name redis --template-file=aws/redis.yml
```

## Deploy worker stack

Replace USER and SECRET with the mongo user and secret for your Atlas database.

```
aws cloudformation deploy --stack-name worker --template-file=aws/worker.yml --parameter-overrides ServiceName=worker ImageUrl=654814900965.dkr.ecr.us-east-1.amazonaws.com/worker:latest DesiredCount=1 MongoUri="mongodb+srv://USER:SECRET@voteapp-cluster-pg5mx.mongodb.net"
```

## Deploy voteapi stack

```
aws cloudformation deploy --stack-name voteapi --template-file=aws/voteapi.yml --parameter-overrides ServiceName=voteapi ImageUrl=654814900965.dkr.ecr.us-east-1.amazonaws.com/voteapi:latest ContainerPort=3000 DesiredCount=1 MongoUri="mongodb+srv://USER:SECRET@voteapp-cluster-pg5mx.mongodb.net"
```


## Notes / Helpful links

[Voting App]: https://github.com/subfuzion/docker-voting-app-nodejs

[Nathan Peck's blog series]: https://medium.com/containers-on-aws/building-a-socket-io-chat-app-and-deploying-it-using-aws-fargate-86fd7cbce13f




