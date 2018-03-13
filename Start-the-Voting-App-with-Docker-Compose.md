Run the following command from the root directory of the repo:

    $ docker-compose up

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
Total votes -> cats: 4, dogs: 0 ... CATS WIN!
```

When you are finished:

    # remove the stack (if you're in the terminal running the stack, first press ctrl-c)
    $ docker-compose -f docker-compose.yml rm -f
