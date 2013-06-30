Customers have reported that database operations are serialized during a big transaction commit or abort.  We have found that the multi operation lock is the culprit.

1. A big transaction commits or aborts.  It grabs a read lock on the multi operation lock and then processes its rollback log.  For a big transaction, this can take a long time.
2. When the checkpoint thread tries to take a checkpoint while during the commit or abort of a big transaction, it tries to grab a write lock on the multi operation lock and blocks because there is a read lock granted to the big transaction.
3. Any other transaction that commits or aborts tries to grab a read lock on the multi operation lock.  The lock is not granted because there is a write lock pending and the lock prefers writers over readers.  All commits or aborts are suspended until the big transaction commit or abort finishes and the checkpoint completes.  The time here is proportional to the size of the big transaction.

## Lock Splitting

Suppose that the multi operation lock is split into two locks: a big multi operation lock and a small multi operation lock.  When a big transaction commits or aborts, the big multi operation lock is read locked.  Similarly, when a small transaction commits or aborts, the small multi operation lock is read locked.  The checkpoint thread grabs a write lock on the big multi operation lock and then a write lock on the small multi operation lock.

Suppose that there are one or more big transactions committing or aborting.  The checkpoint thread will be blocked until all of the big transactions complete.  However, small transactions continue to be completed since the checkpoint thread is waiting to write lock the big multi operation lock and the small transactions grab the small multi operation lock.   This solves the serialization problem for small transactions.  However, any new big transactions that start to commit or abort while a checkpoint is trying to grab a write lock on the big multi operation lock will be suspended.

## What is a big transaction?

A big transaction can be defined as a transaction that has spilled it rollback log to the rollback file.

## Problems not solved

1. Since the checkpoint thread is suspended behind one or more big transactions, the time between checkpoints is proportional to the size of the big transaction.  Since this can be arbitrarily large, the recovery log can get very large and so can the crash recovery time.
2. Any fractal tree operation that needs a checkpoint can be delayed arbitrarily long by a big transaction.  For example, hot indexing checkpoints.

