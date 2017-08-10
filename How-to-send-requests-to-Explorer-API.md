## Preparing

Clone [`cardano-sl`](https://github.com/input-output-hk/cardano-sl/) repository:

```
$ git clone git@github.com:input-output-hk/cardano-sl.git
$ cd cardano-sl
```

Build it:

```
$ ./scripts/build/cardano-sl.sh
```

Run [`tmux`](https://github.com/tmux/tmux):

```
$ tmux
```

Then launch nodes:

```
$ ./scripts/launch/demo-with-wallet-api.sh
```

By default 3 nodes will be started.

## Send requests via curl

You can send requests via [`curl`](https://curl.haxx.se/). Default port for explorer API is `8100`.

For example:

```
$ curl http://localhost:8100/api/blocks/pages/total
```

Possible response:

```
{"Right":0}
```

Please see [online documentation for Explorer API](https://cardanodocs.com/technical/explorer/api/) for complete information.

## Send requests via Postman

You can send requests using [Postman](https://www.getpostman.com/) program as well.