If you have not yet initialized a [Docker Swarm](https://docs.docker.com/engine/swarm/),
enter:

    $ docker swarm init

Once you have initialized a swarm, then deploy the stack. Enter the following
from the root directory of the repo:

    $ docker stack deploy --compose-file docker-stack.yml vote

You can test it with the `voter` CLI:

```
$ docker run -it --rm --network=host --name=voter subfuzion/voter vote
? What do you like better? (Use arrow keys)
  (quit)
❯ cats
  dogs
```

You can print voting results:

```
$ docker run -it --rm --network=host --name=voter subfuzion/voter results
Total votes -> cats: 1, dogs: 0 ... CATS WIN!
```

When you are finished:

    # remove the voter CLI container
    $ docker rm voter

    # remove the stack
    $ docker stack rm vote



