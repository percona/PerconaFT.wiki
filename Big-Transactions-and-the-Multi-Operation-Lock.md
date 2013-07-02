Customers have reported that database operations are serialized during a big transaction commit or abort.  We have found that the multi operation lock is the culprit.

1. When a big transaction commits or aborts, it grabs a read lock on the multi operation lock and then processes its rollback log.  For a big transaction, this can take a long time.
2. When a checkpoint is started and a big transaction commit or abort is running, the checkpoint operation blocks when it tries to grab a write lock on the multi operation lock.
3. Any other transaction that commits or aborts tries to grab a read lock on the multi operation lock.  The lock is not granted because there is a write lock pending and the lock prefers writers over readers.  All commits or aborts are suspended until the big transaction commit or abort finishes and the checkpoint completes.  The time here is proportional to the size of the big transaction.

## Splitting the Multi Operation Lock

Suppose that the multi operation lock is split into two locks: a big multi operation lock and a small multi operation lock.  When a big transaction commits or aborts, the big multi operation lock is read locked.  When a small transaction commits or aborts, the small multi operation lock is read locked.  The checkpoint operation grabs a write lock on the big multi operation lock and then a write lock on the small multi operation lock.

Suppose that there are one or more big transactions committing or aborting.  The checkpoint operation will be blocked until all of the big transactions complete.  However, small transactions continue to be completed since the checkpoint thread is waiting to write lock the big multi operation lock and the small transactions grab the small multi operation lock.   This solves the serialization problem for small transactions.  However, any new big transaction that starts to commit or abort while a checkpoint is trying to grab a write lock on the big multi operation lock will be suspended.

## What is a big transaction?

A big transaction can be defined as a transaction that has spilled it rollback log to the rollback file.

## Problems not solved

1. Since the checkpoint thread is suspended behind one or more big transactions, the time between checkpoints is proportional to the size of the big transaction.  Since this can be arbitrarily large, the recovery log can get very large and so can the crash recovery time.
2. Any fractal tree operation that needs a checkpoint can be delayed arbitrarily long by a big transaction.  For example, hot indexing checkpoints.

## MySQL test case
1. set global tokudb_checkpoint_on_flush_logs=true.
2. abort a big transaction.
3. flush logs (should block).
4. insert a row into the same table that the big transaction was writing to.  this should succeed.
5. when the big txn finally completes, the flush logs should do a checkpoint and complete.

