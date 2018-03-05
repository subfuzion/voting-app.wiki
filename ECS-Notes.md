AWS ECS DEMO

## Notes / Helpful links

https://github.com/subfuzion/docker-voting-app-nodejs

https://medium.com/containers-on-aws/building-a-socket-io-chat-app-and-deploying-it-using-aws-fargate-86fd7cbce13f

https://medium.com/containers-on-aws/scaling-a-realtime-chat-app-on-aws-using-socket-io-redis-and-aws-fargate-4ed63fb1b681

https://node.university/blog/978472/aws-ecs-containers


## Steps

### Create a repo for the app on AWS ECR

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


3. Build an image

docker build -t voteapp:latest .

4. Push to ECR

Get the repository URI that you create either with the cli or the console. Ex:

654814900965.dkr.ecr.us-east-1.amazonaws.com/voteapp

docker push 654814900965.dkr.ecr.us-east-1.amazonaws.com/voteapp:latest

5. Deploy basic cluster stack

aws cloudformation deploy --stack-name=production --template-file=aws/cluster.yml --capabilities=CAPABILITY_IAM

6. Deploy service stack

aws cloudformation deploy --stack-name voteapp-stack --template-file=recipes/public-service.yml --parameter-overrides ServiceName=voteapp ImageUrl=654814900965.dkr.ecr.us-east-1.amazonaws.com/voteapp:latest ContainerPort=3000 DesiredCount=1



