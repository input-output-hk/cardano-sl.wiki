## Preparing

Clone [`cardano-sl-explorer`](https://github.com/input-output-hk/cardano-sl-explorer) repository:

```
$ git clone git@github.com:input-output-hk/cardano-sl-explorer.git
$ cd cardano-sl-explorer
```

Build it:

```
$ ./scripts/build/cardano-sl.sh
```

Now you can run explorer in development mode.

Run [`tmux`](https://github.com/tmux/tmux):

```
$ tmux
```

Then run explorer:

```
$ ./start-dev.sh
``` 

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