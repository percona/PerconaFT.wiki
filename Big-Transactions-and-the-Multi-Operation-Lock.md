# Big Transactions and the Multi Operation Lock

Customers have reported that database operations are serialized during a big transaction commit or abort.  We have found that the multi operation lock is the culprit.

1. A big transaction commits or aborts.  It grabs a read lock on the multi operation lock and then processes its rollback log.  For a big transaction, this can take a long time.
2. Suppose that the checkpoint thread tries to take a checkpoint while during the commit or abort of a big transaction.  It tried to grab a write lock on the multi operation lock and blocks because there is a read lock granted to the big transaction.
3. Any other transactions that commit or abort try to grab a read lock on the multi operation lock.  The lock is not granted because there is a write lock pending and the lock prefers writers over readers.  All commits or aborts are suspended until the big transaction commit or abort finishes and the checkpoint completes.  The time here is proportional to the size of the big transaction.

## Lock Splitting

Suppose that the multi operation lock is split into two locks: a big multi operation lock and a small multi operation lock.  When a big transaction commits or aborts, the big multi operation lock is read locked.  Similarly, when a small transaction commits or aborts, the small multi operation lock is read locked.  The checkpoint thread write locks the big multi operation lock and then write locks the small multi operation locks.



## What is a big transaction?

## More Problems