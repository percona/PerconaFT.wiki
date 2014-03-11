
We have seen TokuDB lock escalation stall the execution of multiple TokuDB clients for a long time. We will describe how we changed the lock escalation algorithm used by TokuDB and TokuMX so that the cost of lock escalation is picked up by big transactions rather than small transactions. We will also describe how we eliminated a serialization point when running lock escalation.


Transactions in TokuDB and TokuMX accumulate locks on key ranges while they execute. These locks allow multiple transactions to run concurrently. The locks are released when the transaction commits or aborts.

The locks are stored in an in memory data structure that we call the lock tree. There is one lock tree for each fractal tree. The lock tree stores a set of key range and transaction identifier pairs.  

Since the locks are stored in memory, we use a lock escalation algorithm to shrink the memory footprint of the locks by merging key ranges.  The merged key ranges must have the same transaction identifier. 
The result of lock escalation is that there are fewer lock ranges in the memory, so the memory footprint is smaller. One downside of lock escalation is that the merged key range may include keys that were not explicitly locked by the application. This will result in less transactional concurrency.

Lock escalation is run when the memory footprint of all of the locks exceeds the lock memory limit. The limit is set when the database server is started. Whenever a transaction needs a lock, it checks the total memory footprint of the locks.  If the lock memory footprint is over the limit, then lock escalation is run on all of the lock trees.

How expensive can lock escalation be?

What are big transactions?

Describe lock escalation and big transactions algorithm.

Lock escalation serialization.
