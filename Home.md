# Strategy for indexing only specific contracts

_cmd/indexer/indexer/boost.go_

Assuming boost's external indexer is always disabled and we rely solely on RPC,

`Sync` is the main function of concern.

- `vestingMigration`
   ```
   bi.rpc.GetContractsByBlock(head.Level)
   ```
- `standartMigration`
  ```
  contracts, err := bi.Contracts.GetMany(map[string]interface{}{
      "network": bi.Network,
  })
  ```
- Filtering these(`GetContractsByBlock` in vestingMigration, `bi.Contracts` in standartMigration) should limit the db storage to only specific contract data.
- `getDataFromBlock`
  ```
  data, err := bi.rpc.GetOperations(head.Level)
  ```
  Filtering operations will limit the ElasticSearch data as well