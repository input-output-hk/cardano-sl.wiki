## Build

Clone [`cardano-sl-explorer`](https://github.com/input-output-hk/cardano-sl-explorer) repository:

```
$ git clone git@github.com:input-output-hk/cardano-sl-explorer.git
$ cd cardano-sl-explorer
```

Build it:

```
$ ./scripts/build/cardano-sl.sh
```

## Run

Now you can run explorer in development mode.

Run [`tmux`](https://github.com/tmux/tmux):

```
$ tmux
```

Then run explorer:

```
$ ./start-dev.sh
```

## Send requests to Explorer API

Please see [this article](https://github.com/input-output-hk/cardano-sl/wiki/How-to-send-requests-to-Explorer-API).