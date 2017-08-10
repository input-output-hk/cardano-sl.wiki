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

Now you have `cardano-explorer*` executables.

To see help information run it:

```
$ stack exec -- cardano-explorer --help
```

## Run

Now you can run explorer in development mode. Please make sure you have installed [`tmux`](https://github.com/tmux/tmux) program:

```
$ tmux
$ ./start-dev.sh
```