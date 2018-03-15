This article is also available as a [blog post](https://medium.com/@tonypujals/deploy-the-voting-app-to-aws-ecs-with-fargate-cb75f226408f).

## Overview

This article walks through deploying the Node.js version of the classic Docker [Voting App] to
[AWS ECS] using [Fargate].

The Voting App consists of a number of backend services, and the clever thing about using
Fargate is that it saves us the trouble of having to manage EC2 infrastructure. Rather than focusing
on deployment at the (EC2) machine level, we can focus on our application topology by packaging our
services as Docker images, pushing them to the [Amazon Elastic Container Registry], and letting
Fargate handle automated infrastructure provisioning and management for us.

To configure the task definitions for our containers as well as other resources to assemble the
application, we will leverage a few [AWS CloudFormation] templates from [Nathan Peck's blog series]
(and you can find more in [Nathan Pecks's CloudFormation Templates for Fargate] repo). The use of templates
gives us the benefit of reusable infrastructure-as-code, further fortifying an automation strategy.

The application comprises a number of services. At a high level, the architecture looks like this:

![Voting App diagram](https://raw.githubusercontent.com/subfuzion/docker-ucdavis-coursera/master/images/voting-app-arch-1.png)

In addition to using Fargate and ECS, we will also leverage two other services for this particular
deployment: [Amazon ElastiCache] for Redis for message queuing and [MongoDB Atlas] for queries and data storage (in the same region). By the end of this article, this is what our physical deployment will look like:

![Voting App diagram](https://raw.githubusercontent.com/subfuzion/docker-ucdavis-coursera/master/images/voting-app-arch-2.png)

### Application components

#### Vote Client

![Vote Client](https://raw.githubusercontent.com/subfuzion/docker-ucdavis-coursera/master/images/computer.png)

The command-line [Vote Client] application communicates with the Vote API service to cast votes and query voting results.

#### Vote API

![Vote API](https://raw.githubusercontent.com/subfuzion/docker-ucdavis-coursera/master/images/api-management.png)

Container instances of this service host the REST [Vote API] on the back end. When a vote is posted to the API, the service pushes it to a queue for subsequent, asynchronous processing by workers. When a request is
made for vote results, the service queries the database where votes are stored by workers processing
the queue. Service instances push votes to Redis using the Voting App's [queue package] and query MongoDB
using the [database package].

#### Worker

![Vote Worker](https://raw.githubusercontent.com/subfuzion/docker-ucdavis-coursera/master/images/worker-role.png)

Container Instances of the [Vote Worker] service watch the queue for votes and store them in the database. Workers pop votes from Redis using the Voting App's [queue package] and store them in MongoDB using the 
[database package].

#### Queue

![Vote Queue](https://raw.githubusercontent.com/subfuzion/docker-ucdavis-coursera/master/images/queue.png)

The hosted Redis service ([Amazon ElastiCache]).

#### Database

![Vote Database](https://raw.githubusercontent.com/subfuzion/docker-ucdavis-coursera/master/images/database-generic.png)

The hosted MongoDB service ([MongoDB Atlas]).


## What we will be doing

We will deploy the Voting App to the cloud using a combination of AWS ECS, Amazon ElastiCache,
and Atlas MongoDB to host our services. We will build and push our service images to Amazon ECR, use CloudFormation templates with Fargate to start our containers and wire up Redis, and then test
the application with the command-line client app.

> If you want to, you can try running the [Voting App] on your own computer first. There is nothing
you need to install except [Docker] itself, such as [Docker for Mac] and [Docker for Windows].
>
> This is the beauty of Docker container technology! You don't need to install Node.js, Redis, or MongoDB
at all, let alone the specific versions needed for this application to work, just so you can test drive
the application (or hack on it if you want to clone the [Voting App] repo).

The awesome thing about Fargate technology is that you don't need to provision and manage a cluster of machines; instead, you will declare the topological relationships and desired performance characteristics of your application services.

Nevertheless, at this stage, we don't have a fully automated delivery pipeline yet, and in any
case, the intention for this article is to understand the process of deploying the application.
Therefore, we will walk through the following administrative tasks that will need to be performed
to jump start the application.

1. [Set up a MongoDB cluster with Atlas](#1-setting-up-a-mongodb-cluster-with-atlas)
2. [Build our service images and push them to AWS ECR](https://github.com/subfuzion/docker-voting-app-nodejs/wiki/ECS-Notes#2-build-our-service-images-and-push-them-to-aws-ecr)
3. [Deploy our basic stack using a CloudFormation template](https://github.com/subfuzion/docker-voting-app-nodejs/wiki/ECS-Notes#3-deploy-our-basic-stack-using-a-cloudformation-template)
4. [Deploy our Redis stack using a CloudFormation template](https://github.com/subfuzion/docker-voting-app-nodejs/wiki/ECS-Notes#4-deploy-our-redis-stack-using-a-cloudformation-template)
5. [Deploy our ECS vote api and worker stacks using CloudFormation templates for Fargate](https://github.com/subfuzion/docker-voting-app-nodejs/wiki/ECS-Notes#5-deploy-our-ecs-vote-api-and-worker-stacks-using-cloudformation-templates-for-fargate)
6. [Use the voter command-line client to cast a few votes and query the results](https://github.com/subfuzion/docker-voting-app-nodejs/wiki/ECS-Notes#6-use-the-voter-command-line-client-to-cast-a-few-votes-and-query-the-results)

## 1. Set up a MongoDB cluster with Atlas

In keeping with the theme of this article, we want to avoid provisioning machine infrastructure for our services, and that includes our database. (In a future article, we will explore Amazon's fully managed
database services, [Amazon Relational Database Service]; the work to define the SQL schema for MySQL
is currently here in this [gist](https://gist.github.com/subfuzion/f8c66c8aac9e7f73ad773a8605540db5).)

To be able to this with the Voting App's current database, we will use a hosted Database-as-a-Service,
[MongoDB Atlas], provided by MongoDB, Inc. The main disadvantage of this approach is that we need to create
an account with a third-party with separate billing and security management. On the other hand, Atlas does
a superb job of managing the database cluster for us and stores it in the same region in AWS
infrastructure as the rest of our services. This is a neat approach that gets us up and running
quickly with minimal friction and excellent performance.

Create a database.

https://www.mongodb.com/cloud/atlas/pricing

Select AWS us-east-1 (N. Virgina)

Click the "Get Started Free" button. On the next page, make sure "M0" for free tier is selected. Name the cluster `voteapp`.


## 2. Build our service images and push them to AWS ECR

Go to the [ECS Repositories page](https://console.aws.amazon.com/ecs/home?region=us-east-1#/repositories).

If you don't have any repos yet, you will see the following. Click the "Get Started" button.

![ECR Get Started](https://raw.githubusercontent.com/subfuzion/docker-voting-app-nodejs/master/images/ecr-get-started.png)


At the Repositories page, click the "Create repository" button and create a new repo called `voteapp`. When finished, you should see something like the following:

![voteapp repo created](https://github.com/subfuzion/docker-voting-app-nodejs/blob/master/images/ecr-create-repo.png?raw=true)


### Get the ECR login for docker

As you can see from the previous image, steps 1 and 2 are required to ensure that you are logged into ECR. To make it easy to copy and paste, the steps are repeated below:

    $ aws ecr get-login --no-include-email --region us-east-1

This command prints the `docker login` command for you with your credentials for logging into ECR. Copy and paste, then press enter to log in.

    $ docker login -u AWS -p ...
    Login Succeeded


### Build the api and worker service images and push to the `voteapp` ECR repo

Save the repo root in an environment variable for the next steps.

    $ VOTEAPP_ROOT=$PWD

Build and push the worker service image

    $ cd $VOTEAPP_ROOT/src/worker
    $ docker build -t worker .
    $ docker tag worker 654814900965.dkr.ecr.us-east-1.amazonaws.com/worker
    $ docker push 654814900965.dkr.ecr.us-east-1.amazonaws.com/worker

Build and push the vote api service image

    $ cd $VOTEAPP_ROOT/src/vote
    $ docker build -t voteapi .
    $ docker tag voteapi 654814900965.dkr.ecr.us-east-1.amazonaws.com/voteapi
    $ docker push 654814900965.dkr.ecr.us-east-1.amazonaws.com/voteapi

## 3. Deploy our basic stack using a CloudFormation template

The following command will create the initial stack with the essential cluster resources (security groups, roles, http load balancer, etc.).

    $ aws cloudformation deploy --stack-name=voteapp --template-file=aws/cluster.yml --capabilities=CAPABILITY_IAM

Once the stack is deployed, we need to note the public address. Store it in a shell variable to
use later when we supply it to the client.

    $ VOTEAPI=http://votea-Publi-HITZXMI6PWK9-1460364739.us-east-1.elb.amazonaws.com

## 4. Deploy our Redis stack using a CloudFormation template

```
aws cloudformation deploy --stack-name redis --template-file=aws/redis.yml
```

## 5. Deploy our ECS vote api and worker stacks using CloudFormation templates for Fargate

Deploy the worker stack. Replace USER and SECRET with the mongo user and secret for the Atlas database.

> **Important Note**: Passing confidential information like `SECRET` in plaintext is **not** a good practice.
For an AWS deployment, we would want to use the [AWS Key Management Service] to generate a [data key] that we would then use to encrypt the secret. In the service implementation we would use the AWS SDK (for Node.js in this case) to decrypt the secret on the backend. This is beyond the scope of this article, but we will examine this approach in detail in a future post.

```
aws cloudformation deploy --stack-name worker --template-file=aws/worker.yml --parameter-overrides ServiceName=worker ImageUrl=654814900965.dkr.ecr.us-east-1.amazonaws.com/worker:latest DesiredCount=1 MongoUri="mongodb+srv://USER:SECRET@voteapp-cluster-pg5mx.mongodb.net"
```

Deploy vote api stack. Replace USER and SECRET with the mongo user and secret for the Atlas database.

```
aws cloudformation deploy --stack-name voteapi --template-file=aws/voteapi.yml --parameter-overrides ServiceName=voteapi ImageUrl=654814900965.dkr.ecr.us-east-1.amazonaws.com/voteapi:latest ContainerPort=3000 DesiredCount=1 MongoUri="mongodb+srv://USER:SECRET@voteapp-cluster-pg5mx.mongodb.net"
```

## 6. Use the voter command-line client to cast a few votes and query the results

We will need to use the VOTEAPI shell variable we set in Step #3.

If you have the supported versions of Node and Yarn installed on your system, you can run the client
as shown here:

    $ cd $VOTEAPP_ROOT/src/voter
    $ yarn

    $ VOTE_API_URI=$VOTEAPI npm start vote
    ? What do you like better? cats

    $ VOTE_API_URI=$VOTEAPI npm start results
    Total votes -> cats: 1, dogs: 0 ... CATS WIN!


But perhaps you don't have Node or Yarn installed, or you don't want to worry about ensuring you
have the necessary version. You can simply run the client using Docker:

    $ cd $VOTEAPP_ROOT/src/voter
    $ docker build -t voter .
    $ alias voter='docker run -it --rm -e VOTE_API_URI=$VOTEAPI voter'

    $ voter vote
    $ voter results

## Takeaway


## Credits

[Nathan Peck] for taking time to review the article, making the suggestions to jump start the demo by using [MongoDB Atlas], suggesting [AWS Key Management Service] to protect secrets, and for sharing his CloudFormation templates.

[amido/azure-vector-icons] for their very nice icons ([Creative Commons 1.0 license](https://raw.githubusercontent.com/amido/azure-vector-icons/master/LICENSE)).


## References

[Amazon DynamoDB]

[Amazon Relational Database Service]

[Amazon Elastic Container Registry]

[Amazon ElastiCache]

[AWS CloudFormation]

[AWS Key Management Service]

[Nathan Pecks's CloudFormation Templates for Fargate]

[Docker]

[Docker for Mac]

[Docker for Windows]

[Fargate]

[MongoDB Atlas]

[Nathan Peck's blog series]

[Voting App]

-----

[Amazon DynamoDB]: https://aws.amazon.com/dynamodb/

[Amazon Relational Database Service]: https://aws.amazon.com/rds

[Amazon Elastic Container Registry]: https://aws.amazon.com/ecr/

[Amazon ElastiCache]: https://aws.amazon.com/elasticache/

[amido/azure-vector-icons]: https://github.com/amido/azure-vector-icons

[AWS CloudFormation]: https://aws.amazon.com/cloudformation

[AWS ECS]: https://aws.amazon.com/ecs/

[AWS Key Management Service]: https://aws.amazon.com/kms/

[Nathan Pecks's CloudFormation Templates for Fargate]: https://github.com/nathanpeck/aws-cloudformation-fargate

[data key]: https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#data-keys

[database package]: https://github.com/subfuzion/docker-voting-app-nodejs/tree/master/src/database

[Docker]: https://docs.docker.com/install/

[Docker for Mac]: https://docs.docker.com/docker-for-mac/install/

[Docker for Windows]: https://docs.docker.com/docker-for-windows/install/

[Fargate]: https://aws.amazon.com/fargate/

[MongoDB Atlas]: https://www.mongodb.com/cloud/atlas

[Nathan Peck]: https://twitter.com/nathankpeck

[Nathan Peck's blog series]: https://medium.com/containers-on-aws/building-a-socket-io-chat-app-and-deploying-it-using-aws-fargate-86fd7cbce13f

[queue package]: https://github.com/subfuzion/docker-voting-app-nodejs/tree/master/src/queue

[Vote API]: https://github.com/subfuzion/docker-voting-app-nodejs/tree/master/src/vote

[Vote Client]: https://github.com/subfuzion/docker-voting-app-nodejs/tree/master/src/voter

[Vote Worker]: https://github.com/subfuzion/docker-voting-app-nodejs/tree/master/src/worker

[Voting App]: https://github.com/subfuzion/docker-voting-app-nodejs
