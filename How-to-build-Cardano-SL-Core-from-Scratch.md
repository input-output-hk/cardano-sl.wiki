This manual describes how to build Cardano SL Core from the source code. Tested on the clean Ubuntu 14.04.5 (64bit) installation. It should work on other Linux distros and macOS as well.

## Git

Install `git` program:

```
$ sudo apt-get install git
```

If you'll see this error message:

```
E: Unable to locate package git
```

you can change the server where Ubuntu takes software packages from. Open `System Settings -> Software & Updates`, click to `Ubuntu Software` tab and change `Download from: Main server`.

## Get Cardano SL

Now you have to get source code of Cardano SL. If you want just get the source code, clone repository via HTTPS:

```
$ git clone https://github.com/input-output-hk/cardano-sl.git
```

But if you want to contribute, clone it via SSH:

```
$ git clone git@github.com:input-output-hk/cardano-sl.git
```

Please note that it will take a few minutes.

## Build Cardano SL Core

Now you have to prepare for building. You should do these preparing steps only once.

### Preparing: Nix

First of all, you have to install [`nix`](https://nixos.org/nix/) program:

```
$ curl https://nixos.org/nix/install | sh
$ . /home/USER/.nix-profile/etc/profile.d/nix.sh
```

where `USER` is your username.

### Preparing: Environment and Compiler

Now you have to setup build environment and install Haskell compiler:

```
$ cd cardano-sl
$ nix-shell
$ stack setup
```

Please note that these commands will take some time (probably 15 minutes or more).

After that open `stack`'s configuration file `~/.stack/config.yaml` and add these two lines at the end of this file:

```
nix:
  enable: true
```

Save file and close it.

Then do this command:

```
$ export TMPDIR=/tmp
```

### Building

Now you can build Cardano SL:

```
$ ./scripts/build/cardano-sl.sh
```

Please note that for the first time building will take some time (probably 25 minutes or more).

## Launch

After build is finished you'll be able to launch different parts of Cardano SL. For example, to launch `cardano-node` (to see its help information) use this command:

```
$ stack exec -- cardano-node --help
```

For more information about Cardano SL executables please read [this chapter](https://cardanodocs.com/technical/cli-options/) in documentation.