## Prerequisites

Assumed that you already [built and ran Explorer](https://github.com/input-output-hk/cardano-sl/wiki/How-to-build-and-run-Cardano-Explorer).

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