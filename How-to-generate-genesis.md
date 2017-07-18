# Preparation

First, you need to understand, what you generate genesis for. Genesis is ought to be generated to be used on particular cluster. Nodes on this cluster will be launched with particular set of constants and you should generate genesis for this particular set.

Currently we have:
* `testnet` <- for testnet
* `testnet_staging` <- for testnet staging
* `qanet_tns` <- for qa/dev early testing
* `qanet_upd` <- for qa/dev testing of update system (~22 min epochs)

As you may see from `core/constants.yaml`:
* `testnet`, `testnet_staging`, `qanet_tns` have different `protocolMagic`
* `qanet_tns`, `qanet_upd` have same `protocolMagic`

For each different `protocolMagic` we need to generate separate genesis (because genesis has values dependent on `protocolMagic`).
Hence we have `genesisBinSuffix` set differently for all these three.

Each genesis is represented by three files:
```
core/genesis-core-{genesisBinSuffix}.bin
godtossing/genesis-godtossing-{genesisBinSuffix}.bin
genesis-info/{genesisBinSuffix}.log
```

Currently suffixes are:
* `testnet`: `tn`
* `testnet_staging`: `tns`
* `qanet_tns`/`qanet_upd`: `qa`

Files with `.bin` extension are used by cardano-sl's runtime, log file just for to be viewed by developer if there would be need to inspect how genesis was generated (it's simply output of genesis generator).