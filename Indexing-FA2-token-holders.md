BCD Hub API doesn't seem to directly index FA2 transfers. Neither does any other indexers.

However, all FA2 contracts have a common `big_map` ledgers detailing the token ownership info.

1. Use the following API to query for keys at a particular level
```
https://better-call.dev/v1/bigmap/{network}/{ptr}/keys
```
2. After each re-run(blocktime of 30secs/60secs), identify changes and update the db.
3. Create a db model for each token contract with tzAddress as unique constraint
4. Update the tokens against the useraddress

While the `userAddress` can be queried for directly without doing any of the above steps, the db queries might be expensive. Bec. it probably uses SQL's `LIKE` operator.