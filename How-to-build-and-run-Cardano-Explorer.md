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

Now you can run explorer in development mode (please make sure you have installed [`tmux`](https://github.com/tmux/tmux) program):

```
$ tmux
$ ./start-dev.sh
```