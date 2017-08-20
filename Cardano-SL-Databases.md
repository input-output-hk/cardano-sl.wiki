# node-db

```
blocks/index: 22M
blocks/data: 374M
gState/: 11M
lrc: 2.1M
misc: 292K
```
^ sample sizes, for empty blockchain generated for number of epochs

## blocks/index

* `"b" <> headerHash` -> `BlockHeader`

## gState

### common

* `c/tip` -> `HeaderHash`
* `init/gstate` -> `()`
* `c/bot` -> `HeaderHash` *Not updated, to be removed*
* `c/maxsd` -> `ChainDifficulty`

### misc

* `gtSecretStorageKey` -> `GtSecretStorage` <- own generated secret, for last epoch (for which secret was generated)
* `skh/` -> *Unused, to be removed*
* `psk/` -> `[ProxySKLight]`

### utxo

* `"ut/t/" <> txIn` -> `TxOutAux`

### balances

* `"b/s/" <> stakeHolderId` -> `Coin`
* `b/ftssum` -> `Coin` <- total stake

### ssc

* `ssc/` -> `GtGlobalState` <- full state of godtossing

### block extra

Explorer parts: *To be done*
TODO: Why it's not in explorer DB?

### update system

* `us/epoch-proposers/` -> `HashSet StakeholderId`
* `us/slotting/` -> `SlottingData` <- Data necessary for slotting to work
* `"us/cp/" <> softwareVersion` -> `ConfirmedProposalState` <- Confirmed proposals
* `"us/p/" <> upProposalId` -> `ProposalState` <- Proposals
* `"us/cv/" <> applicationName` -> `NumSoftwareVersion` <- actual (confirmed) version for application
* `"us/bvs/" <> blockVersion` -> `BlockVersionState` <- block version registry
   * For all block versions? Or confirmed? Or how?
* `us/adopted-block-version/` -> `(BlockVersion, BlockVersionData)` <- adopted BV

## LRC

### Leaders

* `"l/" <> epochIndex` -> `SlotLeaders` a.k.a. `NonEmpty StakeholderId`

### Richmen

* `"r/ssc/" <> epochIndex` -> `RichmenStakes` <- richmen distribution
   * with threshold got MPC participation
* `"r/us/" <> epochIndex` -> `FullRichmenData` a.k.a. `(Coin, RichmenStakes)` <- total rich stake and distribution
   * with threshold to vote for update
* `"r/dlg/" <> epochIndex` -> `RichmenSet` a.k.a. `HashSet StakeHolderId`
   * with threshold to use heavyweight dlg

### Common

* `c/epoch` -> `EpochIndex` <- epoch up to which LRC is computed

### Issuers

* `"i/" <> epochIndex` -> `HashMap StakeHolderId Coin` <- **TODO** add description (smth related to US, not sure)

### Seed

* `"s/" <> epochIndex` -> `Seed` <- seed for every epoch

## Explorer DB

*To be done*

# wallet-db

# secret.key